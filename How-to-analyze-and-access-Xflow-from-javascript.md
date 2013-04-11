# Analyze dataflows and read data results

XML3D + Xflow provide an interface, that allows to analyze the structure of dataflow and access processed results from JavaScript.

The following interface is provided by all data containers, e.g. ``<data>``, ``<mesh>``, ``<shader>`` and ``<lightshader>``:

```idl
interface XML3DDataElement {
    ... existing attributes and methods ...

    /** Triggers the computation of the graph (if needed) and return resulting data.
     *
     *  @param filter Field names that programmer is interested in, if missing - all fields are requested
     *  @return Computed data.
     */
    XML3DDataResult getResult(optional in DOMString[] filter);

    /** Returns an array that contains names of all available fields that can be requested. */
    DOMString[] getOutputNames();

    /** Returns information about an output without triggering computation */
    XML3DDataChannelInfo getOutputChannelInfo(DOMString name);

    /** Returns information about the attached operator or null if no operator is attached 
        WARNING: Currently not implement
    */
    XML3DComputeInfo getComputeInfo();

    /** Returns information about the attached prototype or null if no prototype is attached 
        WARNING: Currently not implement
    */
    XML3DProtoInfo getProtoInfo();
        
    /** Returns true if the output of the child XML3DDataElement  is directly connected to this 
        XML3DDataElement(e.g. as output, prototype input or operator input) 
        WARNING: Currently not implement
    */
    boolean isOutputConnected(child, outputName);
}
```
