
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

If Scripture Forge still will not run correctly after performing the above commands, you may need a deeper clean:

```bash
cd ~/code/web-xforge
sudo npm install --global pnpm@12.11.2
find test src -name node_modules -print0 | xargs -0 rm -vrf
find test src -name obj -print0 | xargs -0 rm -vrf
dotnet clean
rm -Rf src/SIL.XForge/bin/
rm -Rf src/SIL.XForge.Scripture/bin/
rm -Rf src/SIL.XForge.Scripture/ClientApp/.angular/
rm -Rf src/SIL.XForge.Scripture/ClientApp/dist/
rm -Rf test/SIL.XForge.Tests/bin/
rm -Rf test/SIL.XForge.Scripture.Tests/bin/
cd src/RealtimeServer && pnpm install && cd ../SIL.XForge.Scripture/ClientApp && pnpm install
```

Or on Windows after changing to the web-xforge directory:

```cmd
npm install --global pnpm@12.11.2
FOR /F "tokens=*" %G IN ('DIR /B /AD /S node_modules') DO RMDIR /S /Q "%G"
FOR /F "tokens=*" %G IN ('DIR /B /AD /S obj') DO RMDIR /S /Q "%G"
dotnet clean
RMDIR /S /Q src\SIL.XForge\bin\
RMDIR /S /Q src\SIL.XForge.Scripture\bin\
RMDIR /S /Q src\SIL.XForge.Scripture\ClientApp\.angular\
RMDIR /S /Q src\SIL.XForge.Scripture\ClientApp\dist\
RMDIR /S /Q test\SIL.XForge.Tests\bin\
RMDIR /S /Q test\SIL.XForge.Scripture.Tests\bin\
cd src\RealtimeServer && pnpm install && cd ..\SIL.XForge.Scripture\ClientApp && pnpm install
```