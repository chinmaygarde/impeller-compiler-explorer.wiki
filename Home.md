# Cheat Sheet

* With no arguments specified, the compiler window displays the results of `--metal-ios`.
* Shader target platform can be one of:
  * `--metal-desktop`
  * `--metal-ios`
  * `--opengl-desktop`
  * `--opengl-es`
  * `--runtime-stage-gles`
  * `--runtime-stage-metal`
  * `--runtime-stage-vulkan`
  * `--sksl`
  * `--vulkan`
* Instead of the generated shader, if you want to see the reflection JSON, add the `--reflection-json` flag.
* Instead of the generated shader, if you want to see the reflected C++ header, add the `--reflection-header` flag.
* Instead of the generated shader, if you want to see the reflected C++ source, add the `--reflection-cc` flag.
* The default shader type is assumed to be a fragment shader. If you want to override it, add it the `--entry-point=` flag with the values one of `comp` (Compute), `frag` (Fragment), `tesc` (Tessellation Control), `tese` (Tessellation Evaluation), or `vert` (Vertex).
* The default shader source language is assumed to be GLSL. Specify `--source-language=hlsl` to interpret the source as HLSL instead.