```
[mhuckas-Mac:sbml/software/moccasin] mhucka% make clean
rm -fr dist/MOCCASIN.app dist/moccasin dist/moccasin.exe build
rm -fr ABOUT.html NEWS.html
[mhuckas-Mac:sbml/software/moccasin] mhucka% make
pyinstaller --clean pyinstaller-darwin.spec
56 INFO: PyInstaller: 3.3.1
56 INFO: Python: 3.6.5
63 INFO: Platform: Darwin-16.7.0-x86_64-i386-64bit
65 INFO: UPX is not available.
66 INFO: Removing temporary files and cleaning cache in /Users/mhucka/Library/Application Support/pyinstaller
106 INFO: Extending PYTHONPATH with paths
['/Volumes/SharedFolders/Home/project-files/sysbio/sbml/software/moccasin',
 '/Volumes/SharedFolders/Home/project-files/sysbio/sbml/software/moccasin']
107 INFO: checking Analysis
107 INFO: Building Analysis because out00-Analysis.toc is non existent
107 INFO: Initializing module dependency graph...
128 INFO: Initializing module graph hooks...
129 INFO: Analyzing base_library.zip ...
2826 INFO: running Analysis out00-Analysis.toc
2835 INFO: Caching module hooks...
2838 INFO: Analyzing moccasin/__main__.py
3801 INFO: Processing pre-find module path hook   distutils
4307 INFO: Processing pre-safe import module hook   urllib3.packages.six.moves
8178 INFO: Loading module hooks...
8178 INFO: Loading module hook "hook-certifi.py"...
8179 INFO: Loading module hook "hook-distutils.py"...
8179 INFO: Loading module hook "hook-encodings.py"...
8252 INFO: Loading module hook "hook-pkg_resources.py"...
8530 INFO: Processing pre-safe import module hook   win32com
8756 INFO: Loading module hook "hook-pydoc.py"...
8756 INFO: Loading module hook "hook-pygments.py"...
10080 INFO: Loading module hook "hook-requests.py"...
10081 INFO: Loading module hook "hook-sysconfig.py"...
10086 INFO: Loading module hook "hook-xml.py"...
10199 INFO: Looking for ctypes DLLs
10219 INFO: Analyzing run-time hooks ...
10223 INFO: Including run-time hook 'pyi_rth_pkgres.py'
10224 INFO: Including run-time hook 'pyi_rth_multiprocessing.py'
10235 INFO: Looking for dynamic libraries
10414 INFO: Looking for eggs
10414 INFO: Using Python library /opt/local/Library/Frameworks/Python.framework/Versions/3.6/Python
10421 INFO: Warnings written to /Volumes/SharedFolders/Home/project-files/sysbio/sbml/software/moccasin/build/pyinstaller-darwin/warnpyinstaller-darwin.txt
10470 INFO: Graph cross-reference written to /Volumes/SharedFolders/Home/project-files/sysbio/sbml/software/moccasin/build/pyinstaller-darwin/xref-pyinstaller-darwin.html
10500 INFO: Appending 'binaries' from .spec
10537 INFO: checking PYZ
10538 INFO: Building PYZ because out00-PYZ.toc is non existent
10538 INFO: Building PYZ (ZlibArchive) /Volumes/SharedFolders/Home/project-files/sysbio/sbml/software/moccasin/build/pyinstaller-darwin/out00-PYZ.pyz
11438 INFO: Building PYZ (ZlibArchive) /Volumes/SharedFolders/Home/project-files/sysbio/sbml/software/moccasin/build/pyinstaller-darwin/out00-PYZ.pyz completed successfully.
11457 INFO: checking PKG
11458 INFO: Building PKG because out00-PKG.toc is non existent
11458 INFO: Building PKG (CArchive) out00-PKG.pkg
1210413544 INFO: Building PKG (CArchive) out00-PKG.pkg completed successfully.
1210413551 INFO: Bootloader /opt/local/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/site-packages/PyInstaller/bootloader/Darwin-64bit/runw
1210413551 INFO: checking EXE
1210413552 INFO: Building EXE because out00-EXE.toc is non existent
1210413552 INFO: Building EXE from out00-EXE.toc
1210413553 INFO: Appending archive to EXE /Volumes/SharedFolders/Home/project-files/sysbio/sbml/software/moccasin/dist/moccasin
1210414051 INFO: Fixing EXE for code signing /Volumes/SharedFolders/Home/project-files/sysbio/sbml/software/moccasin/dist/moccasin
1210414059 INFO: Building EXE from out00-EXE.toc completed successfully.
1210414065 INFO: checking BUNDLE
1210414066 INFO: Building BUNDLE because out00-BUNDLE.toc is non existent
1210414067 INFO: Building BUNDLE out00-BUNDLE.toc
1210414617 INFO: moving BUNDLE data files to Resource directory
sed -i '' -e 's/0.0.0/1.3.0/' dist/MOCCASIN.app/Contents/Info.plist
rm -f dist/MOCCASIN.app/Contents/Info.plist.bak
pandoc --standalone --quiet -f gfm -H dev/github-css/github-markdown-css.html -o README.html README.md
inliner -n < README.html > ABOUT.html

0% remaining: html(1)
100%
25% remaining: styles(3)
25% remaining: styles(3)
25% remaining: styles(3)
25% remaining: styles(3)
9% remaining: styles(3), style-attrs(8)
9% remaining: styles(3), style-attrs(8)
9% remaining: styles(3), style-attrs(8)
9% remaining: styles(3), style-attrs(8)
9% remaining: styles(3), style-attrs(8)
9% remaining: styles(3), style-attrs(8)
9% remaining: styles(3), style-attrs(8)
9% remaining: styles(3), style-attrs(8)
9% remaining: styles(3), style-attrs(8)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
5% remaining: styles(3), style-attrs(8), images(11)
4% remaining: styles(3), style-attrs(8), images(13)
4% remaining: styles(3), style-attrs(8), images(13)
4% remaining: styles(3), style-attrs(8), images(13)
4% remaining: styles(3), style-attrs(8), images(13)
4% remaining: styles(3), style-attrs(8), images(13)
4% remaining: styles(3), style-attrs(8), images(13)
4% remaining: styles(3), style-attrs(8), images(13)
4% remaining: styles(3), style-attrs(8), images(13)
4% remaining: styles(3), style-attrs(8), images(13)
4% remaining: styles(3), style-attrs(8), images(13)
4% remaining: styles(3), style-attrs(8), images(13)
4% remaining: styles(3), style-attrs(8), images(13)
4% remaining: styles(3), style-attrs(8), images(13)
8% remaining: styles(2), style-attrs(8), images(13)
12% remaining: styles(1), style-attrs(8), images(13)
16% remaining: styles(1), style-attrs(7), images(13)
20% remaining: styles(1), style-attrs(6), images(13)
24% remaining: styles(1), style-attrs(5), images(13)
28% remaining: styles(1), style-attrs(4), images(13)
32% remaining: styles(1), style-attrs(3), images(13)
36% remaining: styles(1), style-attrs(2), images(13)
40% remaining: styles(1), style-attrs(1), images(13)
44% remaining: styles(1), images(13)
‣ no such file: para.png


44% remaining: styles(1), images(13)
48% remaining: styles(1), images(12)
‣ no such file: dirty-shade.png


48% remaining: styles(1), images(12)
52% remaining: styles(1), images(11)
56% remaining: images(11)
60% remaining: images(10)
64% remaining: images(9)
68% remaining: images(8)
72% remaining: images(7)
76% remaining: images(6)
80% remaining: images(5)
84% remaining: images(4)
88% remaining: images(3)
92% remaining: images(2)
96% remaining: images(1)
100%
Last job: no such file: dirty-shade.png
Time: 2s 743.785ms
pandoc --standalone --quiet -f gfm -H dev/github-css/github-markdown-css.html -o NEWS.html NEWS.md
inliner -n < NEWS.html > NEWS-inlined.html

0% remaining: html(1)
100%
34% remaining: styles(2)
34% remaining: styles(2)
34% remaining: styles(2)
34% remaining: styles(2)
20% remaining: styles(2), images(2)
20% remaining: styles(2), images(2)
20% remaining: styles(2), images(2)
20% remaining: styles(2), images(2)
20% remaining: styles(2), images(2)
40% remaining: styles(1), images(2)
‣ no such file: para.png


40% remaining: styles(1), images(2)
60% remaining: styles(1), images(1)
‣ no such file: dirty-shade.png


60% remaining: styles(1), images(1)
80% remaining: styles(1)
100%
Last job: no such file: dirty-shade.png
Time: 0s 79.479ms
mv NEWS-inlined.html NEWS.html
packagesbuild dev/installer-builders/macos/packages-config/MOCCASIN.pkgproj
Build Successful (5 seconds)
mv dist/MOCCASIN-mac.pkg dist/MOCCASIN-1.3.0-macos-10.12.pkg 
```