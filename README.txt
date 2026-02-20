DOCUMENTATION: Luxury Aurora Estate VR
Developer: [Emmanuel Osafo]
Project Date: February 20, 2026
Total Development Time: Approximately 8 Hours
ATTENTION: This project uses 3D GLB models. Due to browser security (CORS), models will not load if index.html is opened directly from the folder. Please view using a local server (like VS Code Live Server) or upload to a web host.
1. Project Overview
This project is a high-end virtual reality environment built using the A-Frame framework. It features a modern luxury villa set against a dynamic Aurora Borealis sky, complete with a private pool and a collection of three high-end 3D vehicles.
2. Technical Components & Assets
The project utilizes several external .glb models and textures to achieve a "warm aesthetic" in a cold environment:
• Architecture: modern_luxury_villa_house_building.glb.
• Vehicles: maybach.glb, cybertruck.glb, and tesla.glb.
• Skybox: aurora.jpg (360-degree panoramic texture).
• Environment: A grass texture applied to a large plane with repeat mapping for realism.
3. Key Features
• Custom Lighting:
• Ambient Light: Low-intensity purple hue to match the Aurora sky.
• Warm Point Lights: Strategic amber glow (#FFB347) at the street lights and villa entrance to create a welcoming atmosphere.
4. Challenges Faced & Solutions
• The "Invisible" Model Issue: During development, the Maybach disappeared. This was diagnosed as a nesting error where a light source was placed directly inside the gltf-model entity, causing a rendering conflict. Solution: Separated the light and car into a container entity.
• Underground Scaling: Upon importing the Tesla, it appeared buried beneath the grass. This happened because the model's pivot point was at its center, and scaling pushed the bottom half below Y=0. Solution: Adjusted the position on the Y-axis to 0.5 to bring the wheels to ground level.
• Asset Loading Errors: Encountered a 404 Not Found error for the Chevy model. This was caused by an incorrect file extension (.hlb). Solution: Corrected the file extension to .glb in the <a-asset-item> tag.
5. Partially Working Elements
• Shadow Performance: While pcfsoft shadows are enabled for realism, they may cause slight frame rate drops on older mobile hardware.
• Gate Collision: The gate is currently a visual animation; it does not yet include a physics engine to prevent the camera from passing through it.
6. How to Run
1. Ensure all .glb and .jpg files are in the root directory.
2. Launch via a local server (e.g., Live Server) to bypass CORS issues.
3. Controls: Use WASD to move and Mouse to look.