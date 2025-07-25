
You can do a production build of the backend and frontend locally by running the following in the repository root:

```bash
scripts/build-production
```

Then you can attempt to run it with:

```bash
cd artifacts/app
./SIL.XForge.Scripture
```

Note that the production build won't really run without changing what remote servers it
connects to. But it may still prove useful for testing certain things.

# Development settings bundle

You can publish a bundle with development settings, by doing the following. Note that this will fail when dotnet tries to run the angular server (which is not actually done in production). But this might be useful for various investigations.

Modify `scripts/build-production` to add argument:
```diff
-  --self-contained
+  --self-contained -p:ErrorOnDuplicatePublishOutputFiles=false
```

Modify `src/SIL.XForge.Scripture/Migrator.cs` to prevent the method from failing:
```diff
     public static void RunMigrations(string environment)
     {
+        return;
```

Build and run:
```bash
CONFIGURATION=Debug ANGULAR_CONFIG=development scripts/build-production
cd artifacts/app
ASPNETCORE_ENVIRONMENT=Development ./SIL.XForge.Scripture
```

