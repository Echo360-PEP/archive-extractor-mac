# extractor

## A QT base Self Extacting Executable

This application was designed specifically to be uses as a standalone statically linked binary on Mac OSX.

If run without options it just display a dialog with an indeterminate progressbar until the user closes it.

### Options
* -h, --help            Displays this help.
* -v, --version         Displays version information.
* -T, --title <title>   Window Title
* -t, --timeout <#>     Time-Out in seconds
* -a, --archive <path>  Archive Path
* -o, --out <path>      Out Path
* -s, --silent          Silent
* --url <url>           Archive URL
* --sfx <path>          Self-Extracting Executible Path
** Requires:  Archive Path (-a <path>) or Archive URL (--url <url>)
* --dsfx                Dump Self-Extracting Executible
* -x, --execute <path>  Executible Path
* --xarg <string>       Executible Arguments
* --xwait               Wait for Execution to finish
* --license             Display license information.

### Source
- Git: `https://bitbucket.org/turningtech/indeterminate-progressbar.git`


### Dependencies
- QT 5.10 (only tested staticly linked) http://download.qt.io/official_releases/qt/5.10/5.10.0/single/qt-everywhere-src-5.10.0.tar.xz

### Compile
* Build QT 5.10 from source for Static Linking:  http://doc.qt.io/qt-5/osx-deployment.html

 > ./configure -static -prefix $PWD/qtbase -opensource -nomake examples -nomake tests -debug-and-release

 > make -j4

* Use qmake that was built to generate a Makefile, i.e. ~/qt-everywhere-opensource-src-5.6.0/qtbase/bin/qmake

 > qmake Progress.pro -r -spec macx-clang CONFIG+=release CONFIG+=x86_64 LIBS+=-dead_strip

 > make

### License
==============================================================================

   This program is free software; you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
   the Free Software Foundation; either version 2 of the License, or
   (at your option) any later version.

   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Public License for more details.

   You should have received a copy of the GNU General Public License
   along with this program; if not, write to the
   Free Software Foundation, Inc.,
   51 Franklin Street, Fifth Floor, Boston, MA  02110-1301  USA.

   Or visit http://www.gnu.org/licenses/

==============================================================================
