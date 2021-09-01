
# Loading an input mesh database

Loading of an input mesh is based on the algorithm described [here](https://ieeexplore.ieee.org/document/8820782). The algorithm can reconstruct an unstructured mesh databases in the distributed memory of supercomputers that allows for efficient parallel loading and processing of databases even if they were not designed for parallel reading. The algorithm is divided into two part: (a) [parsing](#parallel-parsing) of an input database that must be tailored for a particular database format and (b) reconstruction process that builds a mesh from arbitrary scattered data across processes.

## Parallel parsing

MESIO provides several parallel parsers. They can be found in `src/input/parsers` folder. In the case that you want to load currently unsupported format, you can implement your own parser according to the following instructions. 

### Example

The description of how to implement a new parallel parser is provided by the implementation on the following (artificial) mesh format. Let the mesh database has the following properties and structure:

 - database is stored in binary format
 - database contains more regions (mesh components) denoted by keyword `REGION`
 - nodes start after keyword `NODES` followed by the number of nodes (`N`) and x, y, z coordinates for each node
 - elements are grouped to blocks according elements types
 - each element block starts with a `type` keyword (e.g., TETRA4, HEXA8, ...) followed by the number of elements (`M`) of a given type and `M` descriptions of elements connectivity
 - elements connectivity contains offsets to nodes from a given region

The database with two squares and one boundary region can be following:

```
REGION R1
NODES 6
0 0 0
1 0 0
2 0 0 
0 1 0
1 1 0
2 1 0
SQUARE4 2
0 1 4 3
1 2 5 4
REGION BOUNDARY
NODES 3
0 0 0
1 0 0
2 0 0
LINE2 2
0 1
1 2
```

### Create classes for a new format

At first, we need to add classes and options to the configuration.
 1. Add new FORMAT to InputConfiguration into `src/config/input.h`.
 2. Create new folder with a new class in `src/input/parsers/NEW_FORMAT`.
 3. Add `case` for the new format to switch in `src/mesh/mesh.cpp`.
 4. Use class `InputFilePack` for loading all database files.
 5. Scan the database for keywords.
 6. Parse the database according to keywords.

Point 4 - 6 are described in more details below.

### Loading an input database

MESIO provides class for loading mesh database files at once. Loading can be performed with the following code:

```cpp
    InputFilePack meshfile;
    meshfile.commitFiles({ "PATH_TO_DATABASE_FILE" }); // insert path to the database file
    meshfile.prepare(); // prepare reading (according to stripe settigns, etc.)
    meshfile.read(); // load all database
```

### Scanning the loaded database

Scanning can be performed in parallel by `DistributedScanner`. We need to insert all keywords, then call synchronization method.

```cpp
    DistributedScanner parser;
    parser.add("REGION", [&] (const char *c) { _regions.push_back(Region(c)); });
    parser.add("NODES", [&] (const char *c) { _nodes.push_back(Nodes(c)); });
    parser.add("SQUARE4", [&] (const char *c) { _elements.push_back(Elements(c)); });
    parser.add("LINE2", [&] (const char *c) { _elements.push_back(Elements(c)); });
    // insert all elements types here ...

    while (meshfile.next()) {
        parser.scan(); // scan all loaded files (only one file in our case)
    }
    parser.synchronize(_regions, _nodes, _elements); // exchange all found keywords with their metadata at once
```


### Parsing and inserting mesh data to the MESIO library

At the last step, we need to insert parsed data into class `MeshBuilder` defined in `src/input/meshbuilder.h`. This file also contains description of all required parameters.

```cpp
    MeshBuilder mesh;
    for (size_t r = 0, nIDoffset = 0, e = 0; r < _regions.size(); ++r) {
        char* nodes_begin = get_nodes_begin(_nodes[r]); // get starting location of nodes of region `r`
        char* nodes_end = get_nodes_end(_nodes[r]); // get ending location of nodes of region `r`
        mesh.coordinates.insert(mesh.coordinates.end(), reinterpret_cast<double*>(nodes_begin), reinterpret_cast<double*>(nodes_end)));
        mesh.nIDs.resize(mesh.coordinates.size());
        std::iota(mesh.nIDs.begin(), mesh.nIDs.end(), nIDoffset + (nodes_begin - _nodes[r].begin) / sizeof(double));

        // for all elements of a given region
        size_t elements_size = _mesh.eIDs.size();
        for ( ; e < _elements.size() && _elements[e].offset < regions[r + 1].offset; ++e) {
            int esize; Element::CODE code;
            switch (_elements[e].type) { // set number of nodes and element type
            case SQUARE4: esize = 4; code = Element::CODE::SQUARE4; break;
            case   LINE2: esize = 2; code = Element::CODE::LINE2; break;
            // ...
            }
            
            char* elements_begin = get_elements_begin(_elements[e]); // get starting location of elements
            char* elements_end = get_elements_end(_elements[e]); // get ending location of elements
            int nelements = (elements_end - elements_begin) / (sizeof(int) * esize);
            mesh.eIDs.resize(mesh.eIDs.size() + nelements);
            mesh.etype.resize(mesh.etype.size() + nelements, (int)code);
            mesh.esize.resize(mesh.esize.size() + nelements, esize);
            for (char* enode = elements_begin; enode != elements_end; enode += sizeof(int)) {
                // we need to add `nIDoffset` in order to set nodes from a given region
                mesh.enodes.push_back(*reinterpret_cast<int*>(enode) + nIDoffset);
            }
        }

        // insert all element from a given region to `eregions`
        mesh.eregions[_regions[r].name] = std::vector<int>(mesh.eIDs.begin() + elements_size, mesh.eIDs.end);

        nIDoffset += _nodes[r].size;
    }

    mesh.build(); // call parallel builder that prepare mesh for a solver
```

