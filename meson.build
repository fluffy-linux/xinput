# SPDX-License-Identifier: MIT
#
# Copyright (c) 2025, Oracle and/or its affiliates.
#
# Permission is hereby granted, free of charge, to any person obtaining a
# copy of this software and associated documentation files (the "Software"),
# to deal in the Software without restriction, including without limitation
# the rights to use, copy, modify, merge, publish, distribute, sublicense,
# and/or sell copies of the Software, and to permit persons to whom the
# Software is furnished to do so, subject to the following conditions:
#
# The above copyright notice and this permission notice (including the next
# paragraph) shall be included in all copies or substantial portions of the
# Software.
#
# THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
# IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
# FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.  IN NO EVENT SHALL
# THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
# LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
# FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
# DEALINGS IN THE SOFTWARE.

project(
  'xinput',
  'c',
  version: '1.6.4',
  license: 'MIT AND HPND-sell-variant',
  license_files: 'COPYING',
  meson_version: '>= 1.1.0',
)
package_string = ' '.join(meson.project_name(), meson.project_version())

cc = meson.get_compiler('c')
conf = configuration_data()
conf.set_quoted('VERSION', meson.project_version())

# Replacement for XORG_DEFAULT_OPTIONS
if cc.has_argument('-fno-strict-aliasing')
  add_project_arguments('-fno-strict-aliasing', language: 'c')
endif

# Obtain compiler/linker options for dependencies
dep_libx11      = dependency('x11', required: true)
dep_libxi       = dependency('xi', required: true, version: '>= 1.2')
dep_inputproto  = dependency('inputproto', required: true, version: '>= 1.5')
dep_libxrandr   = dependency('xrandr', required: true)
dep_libxinerama = dependency('xinerama', required: true)
deps = [dep_libx11, dep_libxi, dep_inputproto, dep_libxrandr, dep_libxinerama]

# XI2 support
have_xi2 = dep_libxi.version().version_compare('>= 1.2.99.2') and \
           dep_inputproto.version().version_compare('>= 1.9.99.15')
conf.set('HAVE_XI2', have_xi2 ? 1 : false)

# XI2.1 support
have_xi21 = dep_libxi.version().version_compare('>= 1.4.99.1') and \
            dep_inputproto.version().version_compare('>= 2.0.99.1')
conf.set('HAVE_XI21', have_xi21 ? 1 : false)

# XI2.2 support
have_xi22 = dep_libxi.version().version_compare('>= 1.5.99.1') and \
            dep_inputproto.version().version_compare('>=  2.1.99.1')
conf.set('HAVE_XI22', have_xi22 ? 1 : false)

config_h = configure_file(output: 'config.h', configuration: conf)
add_project_arguments('-DHAVE_CONFIG_H', language: ['c'])

xinput_sources = [
  config_h,
  'src/buttonmap.c',
  'src/feedback.c',
  'src/list.c',
  'src/setint.c',
  'src/setmode.c',
  'src/setptr.c',
  'src/state.c',
  'src/property.c',
  'src/test.c',
  'src/xinput.c',
  'src/xinput.h',
]

if have_xi2
  xinput_sources += [
    'src/hierarchy.c',
    'src/setcp.c',
    'src/test_xi2.c',
    'src/transform.c'
  ]
endif

executable(
  'xinput',
  xinput_sources,
  dependencies: deps,
  install: true
)

# Man page
prog_sed = find_program('sed')

custom_target(
  'xinput.man',
  input: 'man/xinput.man',
  output: 'xinput.1',
  command: [
    prog_sed,
    '-e', 's/__xorgversion__/"@0@" "X Version 11"/'.format(package_string),
    '-e', 's/__appmansuffix__/1/g',
    '-e', 's/__libmansuffix__/3/g',
    '-e', 's/__filemansuffix__/5/g',
    '-e', 's/__miscmansuffix__/7/g',
    '@INPUT@',
  ],
  capture: true,
  install: true,
  install_dir: get_option('mandir') / 'man1',
)
