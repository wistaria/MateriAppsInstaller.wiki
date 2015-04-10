# Mac OS X (Yosemite)のコンパイル環境設定

1. Mac OS X Marvericks をクリーンインストール
2. App Store から Xcode をインストール
3. Xcodeのライセンスに同意

         sudo xcodebuild -license

4. Xcodeコマンドラインツールをインストール

         xcode-select —install

5. MacPorts をインストール

         curl -O https://distfiles.macports.org/MacPorts/MacPorts-2.3.3-10.10-Yosemite.pkg
         open MacPorts-2.3.3-10.10-Yosemite.pkg

6. 必要な ports (GCC, OpenMPI, Python, CMake, HDF5, wget, git他)をインストール

         sudo port selfupdate         
         sudo port install gcc49
         sudo port select --set gcc mp-gcc49
         sudo port install openmpi-gcc49
         sudo port select --set mpi openmpi-gcc49-fortran
         sudo port install wget subversion scalapack +gcc49 +openmpi fftw-3 +gfortran
         sudo port install cmake
         sudo port install qt4-dev
         sudo port install hdf5-18 +threadsafe
         sudo port install python27 py27-scipy py27-matplotlib
         sudo port install python27 py27-ipython py27-zmq py27-jinja2
         sudo port install git

7. 追加の ports

         sudo port install py27-docutils py27-pysvn py27-mechanize py27-pysvn
         sudo port install py27-psutil py27-wxpython-2.8 py27-opengl
         sudo port install emacs emacs-app ispell python-mode.el
         sudo port install gnuplot graphviz graphviz-gui gvedit
         sudo port install xlsx2csv nkf