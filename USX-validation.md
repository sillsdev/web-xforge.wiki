USX data from the Paratext Data Access API is validated in order to ensure that Scripture Forge does not corrupt Scripture data that it does not know how to properly round-trip. If the `DeltaUsxMapper` class is updated to support new USX data, then Scripture Forge's USX schema should be updated to reflect the corresponding change. The schema is based on the [USX Relax NG schema](https://ubsicap.github.io/usx/schema.html) and can be found at `src/SIL.XForge.Scripture/usx-sf.rnc`. Once the schema is updated, it must be converted to an [XML Schema](https://www.w3.org/TR/xmlschema-1/) file. The schema can be converted using [Trang](https://github.com/relaxng/jing-trang). On Linux, install Trang using

```bash
sudo apt install trang
```

Convert the schema to XML Schema format by running

```bash
cd src/SIL.XForge.Scripture
trang usx-sf.rnc usx-sf.xsd
```
