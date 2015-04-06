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

6. 必要なports (GCC, OpenMPI, Python, CMake, HDF5, wget, git)をインストール

         sudo port selfupdate
         sudo port install gcc49
         sudo port select --set gcc mp-gcc49
         sudo port install openmpi-gcc49
         sudo port select --set mpi openmpi-gcc49-fortran
         sudo port install python27 py27-ipython py27-scipy py27-matplotlib
         sudo port install cmake fftw-3 +gfortran hdf5-18 +threadsafe wget git

7. installer https://github.com/wistaria/installer を使い、env, boost, alps をインストールする