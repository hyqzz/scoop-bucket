# isSlow Scoop bucket

Install [isSlow](https://github.com/hyqzz/isSlow) to see whether a task is using the machine well. Compare per-core load and real clocks, CPU/GPU temperatures, memory and active processes on one terminal screen, then adjust and verify actual throughput. Windows uses the included PowerShell, so no separate runtime installation is needed.

```powershell
scoop bucket add hyqzz https://github.com/hyqzz/scoop-bucket
scoop install isslow
```

Then run:

```powershell
isslow
```

Update:

```powershell
scoop update isslow
```

**isSlow** is the product name; the command is **`isslow`**. The manifest points at the lowercase GitHub Release asset and its SHA256.