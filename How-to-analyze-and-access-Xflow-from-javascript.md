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

The Xflow result can be accessed via this interface:

```idl
interface XML3DDataResult {
    /** Constant values for the type attribute */
    const unsigned short FLOAT = 0;
    const unsigned short FLOAT2 = 1;
    const unsigned short FLOAT3 = 2;
    const unsigned short FLOAT4 = 3;
    const unsigned short FLOAT4X4 = 4;
    const unsigned short INT = 10;
    const unsigned short INT4 = 11;
    const unsigned short BOOL = 20;
    const unsigned short TEXTURE = 30;

    /** Returns an array of names for which values exist in this result */
    getter DOMString[] getNames();

    /** Returns the value of the entry with the given name.
        The value is usually a TypedArray.
        Return null when no entry exists for the given name.
    */
    getter Object getValue(in DOMString name);

    /** Returns the type of the entry with the given name.
        Return null when no entry exists for the given name.
    */
    getter unsigned short getType(in DOMString name);
}
```