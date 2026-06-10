# three-shader-material-notes
My notes on Shader Material

# Uniforms #
mat4 projectionMatrix  
mat4 viewMatrix  
mat4 modelMatrix  
mat4 modelViewMatrix  
mat3 normalMatrix  
vec3 cameraPosition  

# Optional / Conditional #
## Fog ##
ShaderMaterial ({fog: true})
  fogColor  
  fogNear  
  fogFar  
  fogDensity  

## lights ##
ShaderMaterial ({lights: true})
  vec3 ambientLightColor
  vec3 lightProbe[9]

DirectionalLight (struct) directionalLights[NUM_DIR_LIGHTS]
  vec3 direction
  vec3 color
  
PointLight (struct) pointLights[NUM_POINT_LIGHTS]
  vec3 position
  vec3 color
  float distance 9The maximum range/cutoff

SpotLight (struct) spotLights[NUM_SPOT_LIGHTS]
  vec3 position
  vec3 direction
  vec3 color
  float distance: Maximum distance cutoff
  float decay
  float coneCos: The cosine of the outer cone angle
  float penumbraCos: The cosine of the inner penumbra cone angle
  
HemisphereLight (struct) hemisphereLights[NUM_HEMI_LIGHTS]:
  vec3 direction: The sky-to-ground direction
  vec3 skyColor
  vec3 groundColor
  
RectAreaLight (struct) rectAreaLights[NUM_RECT_AREA_LIGHTS]: area-based panel lighting.

## Shadow Map ##
if lights.castShadow = true 
sampler2D directionalShadowMap[NUM_DIR_LIGHT_SHADOWS]: The depth texture containing shadow information from directional cameras
  mat4 directionalShadowMatrix[NUM_DIR_LIGHT_SHADOWS]: Transformation matrices to bring fragment positions into light-clip space to sample shadows
sampler2D spotShadowMap[NUM_SPOT_LIGHT_SHADOWS]: Depth textures
  mat4 spotShadowMatrix[NUM_SPOT_LIGHT_SHADOWS]: projection matrices for spotlight cones
sampler2D pointShadowMap[NUM_POINT_LIGHT_SHADOWS] 
  mat4 pointShadowMatrix[NUM_POINT_LIGHT_SHADOWS]: projection matrices optimized for multi-directional point shadows
