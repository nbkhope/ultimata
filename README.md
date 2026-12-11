![Ultimata 2 Screenshot](docs/ultimata2.png "Ultimata 2")

# Ultimata 2

Game programming experiments using SDL 2.0.

## Goal

Ultimata is a project to build a simple two-dimensional role-playing game, drawing great influence from [Tibia](http://www.tibia.com "Tibia MMORPG") and the [Final Fantasy](https://en.wikipedia.org/wiki/Final_Fantasy "Final Fantasy series") series.

# Simple DirectMedia Layer

For more information about SDL, visit http://www.libsdl.org

## Git Diff with Old Mode 100755 / New Mode 100644

The following command was set on this repository to eliminate the files from git status:

```
git config core.filemode false
```

## MAC OS X Work Environment

When I first started writing Ultimata, I used Dev-Cpp on a Windows machine. To get the project to work with MAC OS X Yosemite, the following had to be done:
- Get the SDL frameworks to the directory /Library/Frameworks (this includes SDL_image, SDL_ttf, SDL_mixer)
- Change all the #include headers to point to
SDL/SDL.h
SDL_image/SDL_image.h
SDL_ttf/SDL_ttf.h
SDL_mixer/SDL_mixer.h
- Add the frameworks to the build options (Build Phases)
- Change Framework Search Paths to /Library/Frameworks
- Change "Objective-C Automatic Reference Counting" to No in Apple LLVM 6.1
- Use custom working directory (Product->Scheme->Edit Scheme, under Options) 
~/dev/Ultimata/Ultimata

## Setting up bzr

go to branch directory, then

```
bzr init 
bzr add *
bzr commit -m "Initial commit"
bzr push lp:~nbkhope/ultimata/2.0
```

```
git init
git add *
git commit -m "Initial commit"

git remote add github git@github.com:nbkhope/ultimata.git
git clone git@github.com:nbkhope/ultimata.git

git push ultimata master
```

## Linux Development

The project builds and runs on Ubuntu 24.04 and 26.04 with GCC, CMake and vcpkg. The setup script installs what is missing, builds the component and runs it. It uses `sudo` to install system packages.

From the root of the repository, start the server:

```
./setup.sh server
```

Then start the game client in a second terminal, and choose "Play" in the menu. The client needs a graphical desktop:

```
./setup.sh client
```

The first build takes several minutes because vcpkg has to be downloaded and has to build the dependencies.

The server uses C++23 and needs GCC 14 or newer. On Ubuntu 24.04, whose default is GCC 13, the script installs `g++-14` and uses it. System packages are installed automatically with `apt` (Debian, Ubuntu) and `dnf` (Fedora). On other distributions, install a C++ compiler, CMake and the packages the script lists first.

To run only the server, you can also use Docker:

```
cd server
docker compose up --build
```

## Windows 11 Development

The project builds and runs on Windows 11 with Visual Studio 2022 (MSVC), CMake and vcpkg.

### Prerequisites

- Git
- [CMake](https://cmake.org/download/) 3.21 or higher
- Visual Studio 2022 with the "Desktop development with C++" workload
- [vcpkg](https://github.com/microsoft/vcpkg), with the `VCPKG_ROOT` environment variable set to its directory (the setup script offers to install it if it is not found)

### Build and run

From the root of the repository, start the server:

```
.\setup.bat server
```

Then start the game client in a second terminal, and choose "Play" in the menu:

```
.\setup.bat client
```

Each command builds the component before running it. The first build takes several minutes because vcpkg has to install the dependencies.

The server must be running on port 8099 before you choose "Play", otherwise the client exits.

To build without the script, see [client/README.md](client/README.md) and [server/docs/README_CROSS_PLATFORM.md](server/docs/README_CROSS_PLATFORM.md).
