__Graph of the involved spaces and the related transforms__
![spaces](https://cloud.githubusercontent.com/assets/3638222/5659146/35b14eb8-970d-11e4-95a7-c0f078dc3e5d.png)

We name transformations according to: fromSpace To destinationSpace, i.e modelToWorld.
Here is a suggestion on structure and what to use as default (please comment if you think that something should be changed) This is implemented in coordinatetransfomer.h, structs.glsl, shaderutils.h, and various other places:

```glsl
struct CameraParameters {
   mat4 worldToView; // Equivalent to view
   mat4 viewToWorld; // Equivalent to viewInverse
   mat4 worldToClip;  // Equivalent to viewProjection
   mat4 clipToWorld;  // Equivalent to viewProjectionInverse
   float nearPlane; // zNear
   float farPlane;   // zFar
};
// Convenience functions to retrieve camera parameters
/* lookAt(vec3 eye, vec3 center, vec3 up) {
    vec3 cameraDir(normalize(center - eye));
    vec3 right(normalize(cross(cameraDir, up)));
    up = (cross(right, cameraDir));
    vec3 lookFrom(dot(right, eye), dot(up, eye), -dot(cameraDir, eye));
    [  right[0], up[0], -cameraDir[0], -lookFrom[0] ] 
    [  right[1], up[1], -cameraDir[1], -lookFrom[1] ] 
    [  right[2], up[2], -cameraDir[2], -lookFrom[2] ] 
    [         0,     0,         0,       1     ]

*/
vec3 right(in CameraParameters camera) { return camera.worldToView[0].xyz; }
vec3 up(in CameraParameters camera) { return camera.worldToView[1].xyz; }
vec3 direction(in CameraParameters camera) { return -camera.worldToView[2].xyz; }
vec3 position(in CameraParameters camera) { return -camera.worldToView[3].xyz; }

struct GeometryParameters {
    mat4 dataToModel;
    mat4 modelToData;
    mat4 dataToWorld;
    mat4 worldToData;
    mat4 modelToWorld;
    mat4 worldToModel;
    mat3 modelToWorldNormalMatrix; // Equivalent to normalMatrix
    mat3 dataToWorldNormalMatrix;  // Equivalent to normalMatrix
};


struct VolumeParameters {
    mat4 dataToModel;
    mat4 modelToData;
    mat4 dataToWorld;
    mat4 worldToData;
    mat4 modelToWorld;
    mat4 worldToModel;
    mat4 worldToTexture;
    mat4 textureToWorld;
    mat4 textureToIndex;                   // Transform from [0 1] to [-0.5 dim-0.5]
    mat4 indexToTexture;                   // Transform from [-0.5 dim-0.5] to [0 1]
    mat3 textureSpaceGradientSpacing;      // Maximum possible distance to go without ending up 
										   // outside of a voxel (half of minimum voxel spacing 
										   // for volumes with orthogonal basis)
    vec3 dimensions;		               // Number of voxels (dim) per axis 
    vec3 reciprocalDimensions;             // 1 over the number of voxels
    float worldSpaceGradientSpacing;       // Spacing between gradient samples in world space 
    float formatScaling;                   // Map value from data range [min,max] to [0,1]
    float formatOffset;
    float signedFormatScaling;             // Map value from data range [min,max] to [-1,1]
    float signedFormatOffset;
};

struct ImageParameters {
    mat4 dataToModel;
    mat4 modelToData;
    mat4 dataToWorld;
    mat4 worldToData;
    mat3 modelToWorld;
    mat3 worldToModel;
    mat3 worldToTexture;
    mat3 textureToWorld;
    mat3 textureToIndex;  // Transform from [0 1] to [-0.5 dim-0.5]
    mat3 indexToTexture; // Transform from [-0.5 dim-0.5] to [0 1]
    vec2 dimensions;
    vec2 reciprocalDimensions;
};

struct LightParameters {
    vec3 position; 
    vec3 ambientColor;
    vec3 diffuseColor; 
    vec3 specularColor;
    int specularExponent;
};