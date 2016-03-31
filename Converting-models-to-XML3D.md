This Wiki page collects ways to convert existing content and ways to export existing content from DCC tools.

Note that objects don't _need_ to be converted to an XML3D format in order to be used in XML3D scenes. XML3D also has a FormatHandler interface that can be used to create plugins to load other formats such as STL or GLTF. Here is a list of available plugins:

* [xml3d-stl-plugin](https://github.com/xml3d/xml3d-stl-plugin) ([example](http://xml3d.github.io/xml3d-stl-plugin/examples/))
* [xml3d-gltf-plugin](https://github.com/xml3d/xml3d-gltf-plugin) (experimental!)
* [MeshLab JSON](http://xml3d.github.io/xml3d-examples/examples/meshlab/meshlab-loader.js) ([example](http://xml3d.github.io/xml3d-examples/examples/meshlab/meshlab.html))
* [OpenCTM](http://xml3d.github.io/xml3d-examples/examples/openctm/openctm-loader.js) ([example](http://xml3d.github.io/xml3d-examples/examples/openctm/openctm.html)) (Remember to include the dependencies too: [ctm.js](http://xml3d.github.io/xml3d-examples/examples/openctm/ctm.js), [lzma.js](http://xml3d.github.io/xml3d-examples/examples/openctm/lzma.js), [openctm-worker.js](http://xml3d.github.io/xml3d-examples/examples/openctm/openctm-worker.js))
* [BLAST](http://xml3d.github.io/xml3d-examples/script/xml3d-blast-loader.js) ([example](http://xml3d.github.io/xml3d-examples/examples/blast/index.html))

Creating your own FormatHandler plugin also isn't so hard, it's described in the wiki page [[Writing a custom FormatHandler plugin]].

## Converters

### Atlas

## Exporters

* The [xml3d-blender-exporter](https://github.com/ksons/xml3d-blender-exporter) project supports Blender >= 2.71 and exports geometry, assets, lights, materials and skeleton-based animations.
* [XML3D Exporter for Cinema4D R12](https://github.com/xml3d/Cinema4D-Exporter)


### Feature comparison

| | Development | XML3D Versions | Assets    | Materials | Rigid Body Animations | Skeletal Animations |
|------|:------:|----------------|:-----------:|:----------:|:--------------------:|:---------------------:|
| [ATLAS](https://github.com/dfki-asr/atlas) | active | 4.8 / (4.9) | yes (xml) | phong | no | no |                    | 
|  [xml3d-blender-exporter](https://github.com/ksons/xml3d-blender-exporter) | active | 4.8, 4.9       | yes (xml) | phong     | no                    | yes                 |
| [Cinema4D-Exporter](https://github.com/xml3d/Cinema4D-Exporter)      | inactive | prior Oct 2011 | no | phong | no | no |
| [assimp2xml3d](https://github.com/csvurt/assimp2xml3d)      | active | 4.8/4.9/5.0 | yes (xml) | phong | no | no |
