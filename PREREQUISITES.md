## NestJS + Next.js Development Prerequisites (Windows)

This guide lists what you need on **Windows** to develop with **NestJS** (backend) and **Next.js** (frontend), plus recommended tooling.

---

### 1. Core system requirements

- **Operating system**: Windows 10/11 (64‑bit).
- **Package manager (recommended)**: `winget` (built into recent Windows 10/11).
  - To check:
    - Open PowerShell and run:
      - `winget --version`

---

### 2. Install Node.js (required for both NestJS and Next.js)

- **Required**: Node.js **LTS** (e.g. 20.x or newer LTS).
- **Why**: Both NestJS and Next.js are Node-based frameworks.

**Option A – via winget (recommended)**

In an **elevated PowerShell** (Run as Administrator):

```powershell
winget install --id OpenJS.NodeJS.LTS -e
```

Then verify:

```powershell
node -v
npm -v
```

You should see Node and npm versions printed without errors.

**Option B – via official installer**

1. Go to the official Node.js downloads page.
2. Download the **LTS (Recommended for most users)** Windows installer.
3. Run the installer and keep the default options.
4. Open a new PowerShell window and verify:

```powershell
node -v
npm -v
```

---

### 3. Choose a package manager (npm / pnpm / yarn)

Any of these work; you only need **one** per project.

- **npm**: ships with Node, no extra install.
- **pnpm** (recommended for monorepos / large projects):

```powershell
npm install -g pnpm
```

- **Yarn**:

```powershell
npm install -g yarn
```

For simplicity, the rest of this doc assumes **npm**, but you can replace `npm` with `pnpm` or `yarn` equivalents.

---

### 4. Git (recommended)

- **Why**: Version control and collaboration.

**Install via winget**

```powershell
winget install --id Git.Git -e
```

Then verify:

```powershell
git --version
```

---

### 5. NestJS CLI (for backend scaffolding)

- **Why**: Quickly generate NestJS projects, modules, controllers, and services.

**Global install (commonly used)**

```powershell
npm install -g @nestjs/cli
```

Verify:

```powershell
nest --version
```

**Local (per-project) alternative**

If you prefer not to install globally:

```powershell
npm install --save-dev @nestjs/cli
```

Then use via:

```powershell
npx nest --version
```

---

### 6. Next.js prerequisites

Next.js itself is installed per-project as a dependency; no global CLI is strictly required.

To create a new Next.js app (Node + npm already installed):

```powershell
npx create-next-app@latest my-next-app
```

Follow the prompts (TypeScript, ESLint, Tailwind, etc. as you prefer).

Inside the generated folder:

```powershell
cd my-next-app
npm run dev
```

Then open your browser at the URL shown (typically `http://localhost:3000`).

---

### 7. Creating a NestJS project

With the Nest CLI installed:

```powershell
nest new my-nest-app
```

Choose **npm** (or your preferred package manager) when asked.

Then:

```powershell
cd my-nest-app
npm run start:dev
```

The Nest server will start (commonly on `http://localhost:3000` by default).

---

### 8. Recommended editor and extensions

- **Editor**: Visual Studio Code.

**Install VS Code via winget**

```powershell
winget install --id Microsoft.VisualStudioCode -e
```

**Recommended VS Code extensions**

- **ESLint**: JavaScript/TypeScript linting.
- **Prettier - Code formatter**: Consistent formatting.
- **NestJS Files** or **NestJS Snippets**: Helpful for NestJS structure/snippets.
- **Thunder Client** or **REST Client**: For testing APIs.

In VS Code, open the **Extensions** view and search for each extension name above.

---

### 9. TypeScript & linting (usually project-local)

Both NestJS and Next.js templates include TypeScript and linting by default, but if you ever need to add them manually to a project:

```powershell
npm install --save-dev typescript @types/node
npm install --save-dev eslint
```

Initialize:

```powershell
npx tsc --init
npx eslint --init
```

---

### 10. Optional: Shared monorepo with NestJS + Next.js

If you plan to host NestJS and Next.js in a single repository/monorepo, also consider:

- **pnpm** or **yarn workspaces** (for workspace management).
- **Nx**:

```powershell
npm install -g nx
```

This lets you generate and manage both NestJS and Next.js apps from one workspace, with shared libraries.

---

### 11. Quick checklist

- **Node.js LTS** installed and `node -v` / `npm -v` work.
- **Package manager chosen** (npm / pnpm / yarn).
- **Git** installed and `git --version` works.
- **NestJS CLI** installed (`nest --version` or `npx nest --version`).
- **Ability to run**:
  - `npx create-next-app@latest my-next-app`
  - `nest new my-nest-app`
- **VS Code + recommended extensions** installed.

Once all of the above are done, you’re ready to develop NestJS and Next.js applications on this machine.

