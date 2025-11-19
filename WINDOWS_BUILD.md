<!--
SPDX-FileCopyrightText: Copyright (c) 2022-2025 trobonox <hello@trobo.dev>

SPDX-License-Identifier: Apache-2.0
-->

# Building Kanri on Windows

This guide provides comprehensive instructions for building the Kanri desktop application on Windows. Kanri is a desktop application built with Vue 3, Nuxt 4, and Tauri 2, which requires several dependencies to build successfully.

## Prerequisites

Before you can build Kanri on Windows, you'll need to install the following:

### 1. **Node.js and Yarn**

- **Node.js**: Download and install the LTS (Long Term Support) version from [nodejs.org](https://nodejs.org/)
  - Recommended: Node.js 20.x or 22.x LTS
  - During installation, make sure to check "Add to PATH"

- **Yarn**: Once Node.js is installed, open PowerShell or Command Prompt and run:
  ```powershell
  npm install --global yarn
  ```
  - Verify installation: `yarn --version`

### 2. **Rust**

Tauri requires Rust to compile the native desktop application backend.

- Visit [rustup.rs](https://rustup.rs/) to download the Rust installer
- Run the installer and follow the default installation steps
- When prompted, select option `1` (Proceed with standard installation)
- After installation, restart your terminal or PowerShell for the changes to take effect
- Verify installation: `rustc --version`

### 3. **Visual Studio Build Tools**

Windows requires the C++ build tools to compile Rust and other native dependencies.

#### Option A: Visual Studio Community (Recommended)
- Download [Visual Studio Community 2022](https://visualstudio.microsoft.com/downloads/)
- During installation, select the "Desktop development with C++" workload
- Make sure these components are checked:
  - MSVC v143 or newer (C++ build tools)
  - Windows 10/11 SDK
  - CMake tools for Windows

#### Option B: Minimal Build Tools Only
- Download [Visual Studio Build Tools 2022](https://visualstudio.microsoft.com/downloads/)
- Run the installer and select "Desktop development with C++" workload
- Install the C++ CMake tools for Windows

After installation, you may need to restart your computer.

### 4. **Git** (Optional, but recommended)

- Download and install from [git-scm.com](https://git-scm.com/download/win)
- Use the default installation settings
- This is recommended if you plan to contribute code changes

## Setup Instructions

Once all prerequisites are installed, follow these steps:

### Step 1: Clone the Repository

Open PowerShell or Command Prompt and run:

```powershell
git clone https://github.com/trobonox/kanri.git
cd kanri
```

Or, if you've forked the repository for contributions:

```powershell
git clone https://github.com/YOUR_USERNAME/kanri.git
cd kanri
```

### Step 2: Install Node Dependencies

Install all required JavaScript dependencies:

```powershell
yarn install
```

This will install all dependencies listed in `package.json`, including:
- Vue 3 and Nuxt 4 for the frontend
- Tauri CLI for desktop bundling
- Build tools and development dependencies

The installation may take several minutes.

### Step 3: Verify Your Environment

Verify that all required tools are properly installed:

```powershell
# Check Node.js version
node --version

# Check Yarn version
yarn --version

# Check Rust version
rustc --version

# Check Cargo version (comes with Rust)
cargo --version
```

## Building Kanri

### Development Build (Recommended for Development)

To start the development build with hot-reload capabilities:

```powershell
yarn tauri dev
```

This command will:
1. Start the Nuxt development server
2. Launch the Kanri desktop application
3. Enable hot-reload so changes are reflected instantly in the running app

The development build is useful for:
- Active development and testing
- Debugging features in real-time
- Testing UI changes without rebuilding

**Keyboard Shortcuts in Development Mode:**
- `Ctrl + Shift + I` - Open developer tools
- `F12` - Toggle DevTools
- Application closes automatically when you close the window

### Production Build

To create an optimized production build:

```powershell
# Step 1: Generate the optimized frontend
yarn generate

# Step 2: Build the desktop application
yarn tauri build
```

**Build Artifacts Location:**
After a successful production build, the executable will be located at:
```
src-tauri/target/release/kanri.exe
```

A Windows installer (`.msi` file) will also be created at:
```
src-tauri/target/release/bundle/msi/kanri_X.X.X_x64_en-US.msi
```

Where `X.X.X` is the current version number.

## Code Linting

Before committing code, run the linter to check for code style issues:

```powershell
yarn lint
```

This will automatically fix most formatting and style issues. Review any remaining issues and fix them manually if needed.

## Troubleshooting Windows Build Issues

### Common Issues and Solutions

#### 1. **"cargo: command not found"**
- **Cause**: Rust is not properly installed or not in PATH
- **Solution**:
  - Reinstall Rust from [rustup.rs](https://rustup.rs/)
  - Restart PowerShell/Command Prompt after installation
  - Verify with `rustc --version`

#### 2. **"cl.exe: command not found" or "Microsoft Visual C++ 14.0 is required"**
- **Cause**: Visual C++ build tools are not installed
- **Solution**:
  - Install Visual Studio Build Tools 2022 from [visualstudio.microsoft.com](https://visualstudio.microsoft.com/downloads/)
  - Select "Desktop development with C++" workload during installation
  - Restart your computer after installation

#### 3. **"error: linker 'link.exe' not found"**
- **Cause**: Windows SDK or C++ tools not properly configured
- **Solution**:
  - Open Visual Studio Installer
  - Click "Modify" on Visual Studio Build Tools
  - Ensure "Windows 10/11 SDK" is checked
  - Repair the installation and restart

#### 4. **"error: Microsoft Visual C++ 14.0 or greater is required"**
- **Cause**: MSVC version too old
- **Solution**:
  - Open Visual Studio Build Tools installer
  - Update to the latest version of MSVC
  - Select "MSVC v143 or newer" during installation
  - Restart your computer

#### 5. **Long Build Times on First Build**
- **Cause**: Compiling Rust and all dependencies for the first time
- **Solution**: This is normal. First builds can take 10-30 minutes depending on your machine
  - Subsequent builds will be much faster due to incremental compilation
  - Use a Ryzen 5 or i5 processor minimum for reasonable build times

#### 6. **"error: failed to resolve: use of undeclared type"**
- **Cause**: Rust dependencies not properly compiled
- **Solution**:
  ```powershell
  cd src-tauri
  cargo clean
  cargo build
  cd ..
  yarn tauri dev
  ```

#### 7. **Out of Memory During Build**
- **Cause**: Insufficient RAM for parallel compilation
- **Solution**:
  - Close unnecessary applications
  - Reduce parallel jobs (optional):
    ```powershell
    cd src-tauri
    cargo build -j 2
    cd ..
    ```

#### 8. **Port Already in Use (port 5173 or port 1430)**
- **Cause**: Another application is using the development server port
- **Solution**:
  - Close other applications using the port, or
  - Configure a different port in `nuxt.config.ts`

### Network Issues

If you encounter network-related errors during `yarn install`:

```powershell
# Clear Yarn cache
yarn cache clean

# Try installing again
yarn install
```

## Windows PowerShell vs Command Prompt

The examples in this guide use PowerShell syntax. If using Command Prompt (cmd.exe):
- Most commands are the same
- Use forward slashes `/` or backslashes `\` in paths interchangeably on Windows

## Performance Tips for Windows Development

1. **Disable Windows Defender Scanning** (Optional)
   - Add the project folder to Windows Defender exclusions to speed up builds
   - Search for "Virus & threat protection" → "Manage settings" → "Add exclusions"

2. **Use SSD**
   - Ensure your project is on an SSD, not a mechanical hard drive
   - This significantly improves build times

3. **Allocate Resources**
   - Close unnecessary applications while building
   - More available RAM helps compilation proceed faster

4. **Git Configuration** (For Contributors)
   - Configure line endings to avoid issues:
     ```powershell
     git config --global core.autocrlf true
     ```

## Development Workflow

### Typical Development Session

1. **Start Development Build**:
   ```powershell
   yarn tauri dev
   ```

2. **Make Code Changes**:
   - Edit Vue components in `components/` or `pages/`
   - Edit Rust code in `src-tauri/src/`
   - The dev build hot-reloads automatically for Vue files

3. **For Rust Changes**:
   - The dev build may need to be restarted (press `Ctrl + C` in PowerShell, then run `yarn tauri dev` again)

4. **Test and Validate**:
   - Use DevTools (`Ctrl + Shift + I`) to debug frontend issues
   - Check console for errors

5. **Commit and Push**:
   ```powershell
   git add .
   git commit -m "feat: your feature description"
   git push origin main
   ```

### Creating a Release for Distribution

To create a release build for distribution to other users:

```powershell
# Generate optimized frontend
yarn generate

# Build the production application
yarn tauri build

# The installer will be at:
# src-tauri/target/release/bundle/msi/kanri_X.X.X_x64_en-US.msi
```

The MSI installer can be distributed to other Windows users, who can then install it like any other Windows application.

## Updating Dependencies

To update Node.js and Rust dependencies periodically:

```powershell
# Update Node dependencies
yarn upgrade-interactive

# Update Rust (stable channel)
rustup update

# Verify everything still builds
yarn tauri build
```

## Getting Help

If you encounter issues not covered in this guide:

1. **Check Tauri Documentation**: [tauri.app/docs](https://tauri.app/docs)
2. **Check Kanri Contributing Guide**: [CONTRIBUTING.md](./CONTRIBUTING.md)
3. **Join Discord**: [discord.gg/J3TZzKAcCy](https://discord.gg/J3TZzKAcCy)
4. **Open an Issue**: [github.com/trobonox/kanri/issues](https://github.com/trobonox/kanri/issues)

---

**Last Updated**: November 2025

**Kanri Version**: 0.8.2+

For the latest information about Kanri, visit [kanriapp.com](https://kanriapp.com)
