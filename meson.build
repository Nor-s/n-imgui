project('Imgui', 'cpp', version: '1.0', default_options: ['cpp_std=c++17'])

cmake = import('cmake')
cmake_opts = cmake.subproject_options()
cmake_opts.add_cmake_defines({
  'SDL_TEST_LIBRARY': 'OFF',
  'SDL_TESTS': 'OFF',
  'SDL_INSTALL_TESTS': 'OFF',
  'SDL_EXAMPLES': 'OFF',
  'SDL_SHARED': 'OFF',
  'SDL_STATIC': 'ON',
})

imgui_inc_dirs = include_directories(['.', 'icons'])
imgui_stb_inc_dirs = include_directories([
  'ImGuiFileDialog/stb',
  'imgui_test_engine/imgui_test_engine/thirdparty/stb',
])

imgui_sources = [
  'imconfig.h',
  'GraphEditor.cpp',
  'GraphEditor.h',
  'ImCurveEdit.cpp',
  'ImCurveEdit.h',
  'ImGradient.cpp',
  'ImGradient.h',
  'imgui_demo.cpp',
  'imgui_draw.cpp',
  'imgui_tables.cpp',
  'imgui_widgets.cpp',
  'imgui.cpp',
  'ImGuizmo.cpp',
  'ImGuizmo.h',
  'ImSequencer.cpp',
  'ImGuiNotify.hpp',
  'imgInspect.h',
  'imgui_neo_internal.cpp',
  'imgui_neo_internal.h',
  'imgui_neo_sequencer.h',
  'imgui_neo_sequencer.cpp',
  'imgui_helper.cpp',
  'imgui_helper.h',
  'imgui_impl_sdl3.cpp',
  'imgui_impl_opengl3.cpp',
]

if host_machine.system() == 'windows'
  imgui_sources += ['imgui_impl_dx11.cpp']
endif

imgui_icons = [
  'icons/icons.cpp',
  'icons/folder.cpp',
  'icons/fontaudio.cpp',
  'icons/fa_brands.cpp',
  'icons/fa_regular.cpp',
  'icons/fa_solid.cpp',
  'icons/webfont.cpp',
  'icons/fork_webfont.cpp',
  'icons/material_icons.cpp',
  'icons/kenney.cpp',
  'icons/StepMath.cpp'
]

if host_machine.system() == 'emscripten'
  sdl3_dep = declare_dependency(
    compile_args: ['-sUSE_SDL=3'],
    link_args: ['-sUSE_SDL=3'],
  )
else
  sdl3_proj = cmake.subproject('SDL3', options: cmake_opts)
  sdl3_targets = sdl3_proj.target_list()
  sdl3_target_candidates = [
    'SDL3::SDL3-static',
    'SDL3-static',
    'SDL3_static',
    'SDL3::SDL3',
    'SDL3-shared',
    'SDL3_shared',
    'SDL3',
  ]
  sdl3_target_name = ''

  foreach candidate : sdl3_target_candidates
    if candidate in sdl3_targets
      sdl3_target_name = candidate
      break
    endif
  endforeach

  if sdl3_target_name == ''
    error('No usable SDL3 target found. Available targets: ' + ', '.join(sdl3_targets))
  endif

  sdl3_dep = sdl3_proj.dependency(sdl3_target_name)
endif
meson.override_dependency('sdl3', sdl3_dep)

cpp = meson.get_compiler('cpp')
dx_deps = []
gl_deps = []

if host_machine.system() == 'windows'
  dx_deps += [
    cpp.find_library('d3d11', required: true),
    cpp.find_library('d3dcompiler', required: true),
    cpp.find_library('dxgi', required: true),
    cpp.find_library('opengl32', required: true),
  ]
else
  gl_dep = dependency('gl', required: false)
  if gl_dep.found()
    gl_deps += [gl_dep]
  endif
endif

imgui_lib = static_library(
  'imgui',
  sources: imgui_sources + imgui_icons,
  include_directories: imgui_inc_dirs,
  dependencies: [sdl3_dep] + dx_deps + gl_deps,
  install: false,
)

imgui_dep = declare_dependency(
  include_directories: [imgui_inc_dirs, imgui_stb_inc_dirs],
  link_with: imgui_lib,
)
meson.override_dependency('imgui', imgui_dep)

imgui_test_engine_inc_dirs = include_directories([
  '.',
  'imgui_test_engine',
  'imgui_test_engine/imgui_test_engine',
  'imgui_test_engine/shared',
])

imgui_test_engine_sources = [
  'imgui_test_engine/imgui_test_engine/imgui_capture_tool.cpp',
  'imgui_test_engine/imgui_test_engine/imgui_te_context.cpp',
  'imgui_test_engine/imgui_test_engine/imgui_te_coroutine.cpp',
  'imgui_test_engine/imgui_test_engine/imgui_te_engine.cpp',
  'imgui_test_engine/imgui_test_engine/imgui_te_exporters.cpp',
  'imgui_test_engine/imgui_test_engine/imgui_te_perftool.cpp',
  'imgui_test_engine/imgui_test_engine/imgui_te_ui.cpp',
  'imgui_test_engine/imgui_test_engine/imgui_te_utils.cpp',
]

imgui_test_engine_lib = static_library(
  'imgui_test_engine_local',
  sources: imgui_test_engine_sources,
  include_directories: imgui_test_engine_inc_dirs,
  dependencies: [imgui_dep, sdl3_dep],
  install: false,
)

imgui_test_engine_dep = declare_dependency(
  include_directories: imgui_test_engine_inc_dirs,
  link_with: imgui_test_engine_lib,
  dependencies: [imgui_dep, sdl3_dep],
)
meson.override_dependency('imgui_test_engine', imgui_test_engine_dep)

set_variable('sdl3_dep', sdl3_dep)
