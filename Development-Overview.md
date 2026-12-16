For developers looking to contribute, here is a quick overview of how Xeno is put together.

Xeno is focused on optimizing Minecraft's rendering across both OpenGL and Vulkan. The main goal is keeping overhead low cutting down unnecessary work on the CPU and GPU so the game runs smoother without getting in the way of normal gameplay or mod compatibility.

Core Architecture

Dual Modloader Support: Xeno supports both Fabric and Neoforge, with shared code sitting in the common module and mod loader specific code in fabric and neoforge modules respectively

Please do not Submit LLM Generated Code