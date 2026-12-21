<p align="center"><img src="https://cdn.jsdelivr.net/gh/tagproject/art/packages/shared-config/banner.svg" alt="Package logo"></p>

<p align="center">
    <a href="https://github.com/tagproject/shared-config/actions"><img src="https://github.com/tagproject/shared-config/actions/workflows/build.yml/badge.svg" alt="Build Status"></a>
    <a href="https://www.npmjs.com/package/@tagproject/shared-config-pkg">
      <img alt="npm: @tagproject/shared-config-pkg" src="https://img.shields.io/npm/v/@tagproject/shared-config-pkg.svg?label=npm%3A%20%40tagproject%2Fshared-config-pkg&labelColor=CB3837&logo=npm&logoColor=white">
    </a>
    <a href="https://www.npmjs.com/package/@tagproject/shared-config-util">
      <img alt="npm: @tagproject/shared-config-util" src="https://img.shields.io/npm/v/@tagproject/shared-config-util.svg?label=npm%3A%20%40tagproject%2Fshared-config-util&labelColor=CB3837&logo=npm&logoColor=white">
    </a>
    <a href="https://github.com/keindev/standard-shared-config"><img src="https://img.shields.io/badge/standard--shared--config-config-green?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADAAAAAfCAYAAACh+E5kAAAACXBIWXMAAAsTAAALEwEAmpwYAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAJQSURBVHgB1VftUcMwDFU4/tMNyAZ0A7IBbBA2CExAmIBjApcJChO0TFA2SJkgMIGRyDNV3TSt26RN353OX/LHUyTZIdoB1tqMZcaS0imBDzxkeWaJWR51SX0HrJ6pdsJyifpdb4loq3v9A+1CaBuWMR0Q502DzuJRFD34Y9z3DXIRNy/QPWKZY27COlM6BtZZHWMJ3CkVa28KZMTJkDpCVLOhs/oL2gMuEhYpxeenPPah9EdczLkvpwZgnQHWnlNLiNQGYiWx5gu6Ehz4m+WNN/2i9Yd75CJmeRDXogbIFxECrqQ2wIvlLBOXaViuYbGQNSQLFSGZyOnulb2wadaGnyoSSeC8GBJkNDf5kloESAhy2gFIIPG2+ufUMtivn/gAEi+Gy4u6FLxh/qer8/xbLq7QlNh6X4mbtr+A3pylDI0Lb43YrmLmXP5v3a4I4ABDRSI4xjB/ghveoj4BCVm37JQADhGDgOA+YJ48TSaoOwKpt27aOQG1WRES3La65WPU3dysTjE8de0Aj8SsKS5sdS9lqCeYI08bU6d8EALYS5OoDW4c3qi2gf7f+4yODfj2DIcqdVzYKnMtEUO7RP2gT/W1AImxXSC3i7R7rfRuMT5G2xzSYzaCDzOyyzDeuNHZx1a3fOdJJwh28fRwwT1QY6Xzf7TvWG6ob/BIGPQ59ymUngRyRn2El6Fy5T7G0zl+JmoC3KRQXyT1xpfiJKIeAemzqBl6U3V5ocZNf4hHg61u223wn4nOqF8IzvF9IxCMkyfQ+i/lnnhlmW6h9+Mqv1SmQhehji4JAAAAAElFTkSuQmCC" alt="Standard Shared Config"></a>

</p>

[Standard Shared Config](https://github.com/keindev/standard-shared-config) for `tagproject` packages with **shared configs**

## Install

```bash
npm install @tagproject/shared-config-pkg --save-dev
# or
npm install @tagproject/shared-config-util --save-dev
```

## Usage

- Add `"prepare:config": "shared-config-[pkg | util]"` to `scripts` property in your `package.json`
- Rename your `prepare` scripts to `prepare:[NAME]`
- Add `"prepare": "run-s prepare:*"`
- Run `npm run prepare`

