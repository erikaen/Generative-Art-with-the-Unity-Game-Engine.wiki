## Video Documentation:
https://youtu.be/CAwt3FQOphw

## Process: 
- Create a Mesh Generator(a initial mesh shape).
  - Start with Initialization: In the Start method, a new mesh is created and assigned to the MeshFilter component of the GameObject this script is attached to.
  - Create the Mesh Shape: CreateShape is called to define the mesh's initial geometry—basically, a flat grid determined by xSize and zSize.
  - Apply Initial Mesh Configuration: UpdateMesh updates the mesh with the initial vertices and triangles, setting up the mesh for further modification.
- Animate the mesh.
  - Animation Loop: The Update method modifies the mesh every frame. It increases timePassed based on the speed and uses this to animate the mesh.
  - Update Vertices: In AnimateMesh, vertex heights are recalculated using Perlin noise, creating a wavy, dynamic terrain effect. This uses timePassed to ensure the animation evolves over time.
- Apply changes to mesh.
  - Mesh Update: UpdateMesh clears the mesh and applies new vertices and triangles. This updates the visual representation of the mesh in the scene.
  - Randomization: Random.value, which returns a random number between 0.0 and 1.0, multiplied by heightMultiplier to determine the initial height of each vertex. 

## Code:
[Mesh Generator Code](https://github.com/erikaen/Generative-Art-with-the-Unity-Game-Engine/blob/main/Week2/particle.cs)

## Challenge: 
- Ensuring that the random selection of particle prefabs from the particlePrefabs array is fair and consistent. 
- Randomizing the positions and rotations of the particles. Particularly in ensuring that the particles are distributed evenly and realistically within the scene. Achieving a natural and visually appealing distribution while avoiding clustering or sparse areas.
- When particles are spawned randomly, there's a risk of collisions between them or with other objects in the scene. 

## Resource:
https://docs.unity3d.com/ScriptReference/Renderer-enabled.html

https://docs.unity3d.com/560/Documentation/ScriptReference/Random.html

## Inspiration:
https://borisfx.com/products/particle-illusion/?product=particle-illusion-pro&host=standalone&purchase-options=new-annual-subscription
<img width="406" alt="Screenshot 2024-03-25 at 10 21 13 PM" src="https://github.com/erikaen/Generative-Art-with-the-Unity-Game-Engine/assets/53731774/151e3c0a-ea98-4f24-918f-ad1638022d88">