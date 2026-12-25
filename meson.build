project('singularity-translate', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-translate"', language: 'c')
subdir('po')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  gtk_dep = dependency('sit-1', version: '>= 4.16')
  gee_dep = dependency('gee-0.8')
  json_dep = dependency('json-glib-1.0')
  soup_dep = dependency('libsoup-3.0')
  secret_dep = dependency('libsecret-1')

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  core_sources = files(
    'legacy/src/backends.vala',
    'legacy/src/store.vala',
    'legacy/src/document.vala',
  )

  executable('singularity-translate',
    core_sources + files(
      'legacy/src/service_client.vala',
      'legacy/src/search.vala',
      'legacy/src/window.vala',
      'legacy/src/tools.vala',
      'legacy/src/translate_bus.vala',
      'legacy/src/agent_intents.vala',
      'legacy/src/app.vala',
    ),
    dependencies: [gtk_dep, gee_dep, json_dep, soup_dep, secret_dep, libsingularity_dep],
    install: true
  )

  backends_test = executable('backends-test',
    core_sources + files('legacy/tests/backends_test.vala'),
    dependencies: [dependency('gio-2.0'), gee_dep, json_dep, soup_dep, secret_dep],
  )
  test_schemas = custom_target('test-schemas',
    input: 'data/dev.sinty.translate.gschema.xml',
    output: 'gschemas.compiled',
    command: [find_program('glib-compile-schemas'), '--strict', '--targetdir=@OUTDIR@', meson.current_source_dir() / 'data'],
  )
  test('backends', backends_test, args: [meson.current_source_dir() / 'translate' / 'tests' / 'fixtures'], depends: test_schemas,
    env: ['GSETTINGS_SCHEMA_DIR=' + meson.current_build_dir(), 'GSETTINGS_BACKEND=memory'])

  executable('singularity-translate-service',
    core_sources + files('legacy/src/service.vala'),
    dependencies: [dependency('gio-2.0'), gee_dep, json_dep, soup_dep, secret_dep],
    install: true
  )

  shared_module('singularity-translate-widget',
    files('legacy/src/service_client.vala', 'legacy/widget/quick_widget.vala'),
    dependencies: [gtk_dep, gee_dep, libsingularity_dep],
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )

  shared_module('translate-tile',
    files('legacy/src/service_client.vala', 'legacy/plugin/translate_tile.vala'),
    dependencies: [gtk_dep, libsingularity_dep, dependency('libpeas-2')],
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'plugins' / 'translate-tile'
  )
else
  foundation_binary = get_option('foundation_binary')
  foundation_service = get_option('foundation_service')
  foundation_widget = get_option('foundation_widget')
  foundation_tile = get_option('foundation_tile')

  if foundation_binary == '' or foundation_service == '' or foundation_widget == '' or foundation_tile == ''
    foundationc = find_program('foundationc')
  endif

  programs = [
    ['singularity-translate', foundation_binary],
    ['singularity-translate-service', foundation_service],
  ]
  foreach program : programs
    if program[1] == ''
      run_command('foundation', 'package', 'prepare', meson.current_source_dir(), check: true)
      custom_target(program[0],
        output: program[0],
        command: [foundationc, 'build', meson.current_source_dir() / program[0],
                  '--backend', 'llvm', '-o', '@OUTPUT@'],
        build_always_stale: true,
        build_by_default: true,
        install: true,
        install_dir: get_option('bindir')
      )
    else
      install_data(program[1],
        rename: program[0],
        install_mode: 'rwxr-xr-x',
        install_dir: get_option('bindir')
      )
    endif
  endforeach

  modules = [
    ['widget', 'libsingularity-translate-widget.so', 'libsingularity_translate_widget.so', foundation_widget,
      get_option('libdir') / 'singularity' / 'widgets'],
    ['plugin', 'libtranslate-tile.so', 'libsingularity_translate_tile.so', foundation_tile,
      get_option('libdir') / 'singularity' / 'plugins' / 'translate-tile'],
  ]
  foreach module : modules
    if module[3] == ''
      bundle = custom_target(module[0] + '-bundle',
        output: module[0] + '-bundle',
        command: [foundationc, 'build-library', meson.current_source_dir() / module[0],
                  '--backend', 'llvm', '--kind', 'shared', '-o', '@OUTPUT@'],
        build_always_stale: true
      )
      custom_target(module[0] + '-module',
        input: bundle,
        output: module[1],
        command: ['cp', '@INPUT@' / 'lib' / module[2], '@OUTPUT@'],
        build_by_default: true,
        install: true,
        install_dir: module[4]
      )
    else
      install_data(module[3],
        rename: module[1],
        install_mode: 'rwxr-xr-x',
        install_dir: module[4]
      )
    endif
  endforeach
endif

install_data('data/dev.sinty.translate.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/dev.sinty.translate.gschema.xml',
  install_dir: get_option('datadir') / 'glib-2.0' / 'schemas'
)

install_data('data/dev.sinty.translate.json',
  install_dir: get_option('datadir') / 'singularity' / 'app-settings'
)

install_data('data/icons/dev.sinty.translate.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.translate.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
      'data/icons/iride/layers/003.svg',
      'data/icons/iride/layers/004.svg',
      'data/icons/iride/layers/005.svg',
      'data/icons/iride/layers/006.svg',
      'data/icons/iride/layers/007.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

service_conf = configuration_data()
service_conf.set('bindir', get_option('prefix') / get_option('bindir'))
configure_file(
  input: 'data/dev.sinty.TranslateService.service.in',
  output: 'dev.sinty.TranslateService.service',
  configuration: service_conf,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

configure_file(
  input: 'data/dev.sinty.translate.service.in',
  output: 'dev.sinty.translate.service',
  configuration: service_conf,
  install: true,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

install_data('data/capabilities/dev.sinty.Translate1.ini', 'data/capabilities/dev.sinty.TranslateService.ini',
  install_dir: get_option('datadir') / 'singularity' / 'capabilities'
)

install_data('data/search-providers/dev.sinty.translate.ini',
  install_dir: get_option('datadir') / 'singularity' / 'search-providers'
)

install_data('data/files-actions/dev.sinty.translate.translate-file.ini',
  install_dir: get_option('datadir') / 'singularity' / 'files-actions'
)

install_data('widget/dev.sinty.translate.quick.widget',
  install_dir: get_option('datadir') / 'singularity' / 'widgets'
)

install_data('plugin/translate-tile.plugin',
  install_dir: get_option('libdir') / 'singularity' / 'plugins' / 'translate-tile'
)

install_data('data/share-targets/dev.sinty.translate.text.ini',
  install_dir: get_option('datadir') / 'singularity' / 'share-targets'
)

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
