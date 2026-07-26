
After updating or switching branches, some of these cleaning steps may be helpful. Run from the repo root directory.

```bash
# Delete obj directories left over from old .NET versions.
find test src -name obj -print0 | xargs -0 rm -vrf
# Clean .NET backend.
dotnet clean
# Install realtime server and frontend dependencies.
cd src/RealtimeServer &&
  pnpm install &&
  cd ../SIL.XForge.Scripture/ClientApp &&
  pnpm install
```

On Windows, replace the `find` command above with:

```cmd
FOR /F "tokens=*" %G IN ('DIR /B /AD /S obj') DO RMDIR /S /Q "%G"
```

If you are moving from a branch that uses npm to a branch that uses pnpm (or vice-versa), you may need a deeper clean:

```bash
cd ~/code/web-xforge
sudo npm install --global pnpm@11.10
find test src -name node_modules -print0 | xargs -0 rm -vrf
find test src -name obj -print0 | xargs -0 rm -vrf
dotnet clean
rm -Rf src/SIL.XForge/bin/
rm -Rf src/SIL.XForge.Scripture/bin/
rm -Rf test/SIL.XForge.Tests/bin/
rm -Rf test/SIL.XForge.Scripture.Tests/bin/
cd src/RealtimeServer && pnpm install && cd ../SIL.XForge.Scripture/ClientApp && pnpm install
```