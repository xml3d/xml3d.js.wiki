## Old Syntax

### Instancing in main document

```xml
<group style="transform: scale3d(...)" >
  <group style="transform: ...">
    <multimesh src="res/houses.xml#house1" style="transform: ..." />
    <multimesh src="res/houses.xml#house2" style="transform: ..." />
    <multimesh src="res/houses.xml#house3" style="transform: ..." />
  </group>
  <multimesh src="res/houses.xml#house4" style="transform: ..." />
  <transform id="t_player" >
  <group transform="#t_player" >
    <multimesh src="res/player.xml#skinned" >
      <subdata name="base" >
        <float name="animKey" >0.12</float>
      </subdata>
    </multimesh>
  </group>
</group>
```
### Static Geometry
```xml
<datalist id="housedatalist" >
  <subdata name="roof" meshtype="triangles" shader="#roofShader" >
    <int name="index" >...</int>
    <float3 name="position" >...</float3>
    <float3 name="normal" >...</float3>
    <float4x4 name="transform">...</float4x4>
  </subdata>
  <subdata name="front" meshtype="triangles" shader="#frontShader" >
    <int name="index" >...</int>
    <float3 name="position" >...</float3>
    <float3 name="normal" >...</float3>
    <float4x4 name="transform">...</float4x4>
  </subdata>
  <subdata name="right" meshtype="triangles" shader="#wallShader" >
    <int name="index" >...</int>
    <float3 name="position" >...</float3>
    <float3 name="normal" >...</float3>
    <float4x4 name="transform">...</float4x4>
  </subdata>
  <subdata name="left" meshtype="triangles" shader="#wallShader" >
    <int name="index" >...</int>
    <float3 name="position" >...</float3>
    <float3 name="normal" >...</float3>
    <float4x4 name="transform">...</float4x4>
  </subdata>
  <subdata name="back" meshtype="triangles" shader="#wallShader" >
    <int name="index" >...</int>
    <float3 name="position" >...</float3>
    <float3 name="normal" >...</float3>
    <float4x4 name="transform">...</float4x4>
  </subdata>
</datalist>
```
### Dynamic Geometry
```xml
<datalist id="sniperdatalist" >
  <subdata name="base">
    <float3 name="position" >...</float3>
    <float3 name="normal" >...</float3>
    <float2 name="texcoord" >...</float2>
    ...
  </subdata >
  <subdata name="head" includes="base" meshtype="triangles" shader="#headShader" >
    <int name="index" >...</int> 
  </subdata>
  <subdata name="eyeball_r" includes="base" meshtype="triangles" shader="#eyeShader" >
    <int name="index" >...</int> 
  </subdata>
  <subdata name="eyeball_l" includes="base" meshtype="triangles" shader="#eyeShader" >
    <int name="index" >...</int> 
  </subdata>
  <subdata name="body" includes="base" meshtype="triangles" shader="#bodyShader" >
    <int name="index" >...</int> 
  </subdata>
  <subdata name="lens" includes="base" meshtype="triangles" shader="#lensShader" >
    <int name="index" >...</int> 
  </subdata>
  <subdata name="lens" includes="base" meshtype="triangles" shader="#lensShader" >
    <int name="index" >...</int> 
  </subdata>
</datalist>

<!-- With embedded skinning -->
<datalist id="sniperSkinned" src="#sniperdatalist" >
  <subdata name="base" compute="dataflow['#skinning']" >
    <data src="#someAnimationData" />
    <float name="animKey">0.0</float>
  </subdata>
</datalist >
```