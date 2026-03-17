If re-creating ([[Development-environment#re-create-guest]]) the vagrant guest using `vagrant box update` on your host will not work due to proxy or other network trouble, the following may be successful to update the vagrant box.

# Download box manually

Use `curl` to download the box on your host. This command can be re-run to resume a download that has failed partway through.

```bash
curl --continue-at - --location --fail --show-error \
  --output marksvc-sfdev-1.3.0.box \
  https://vagrantcloud.com/marksvc/boxes/sfdev/versions/1.3.0/providers/virtualbox/amd64/vagrant.box
```

Verify that the download came thru uncorrupted by doing one of the following:

In Windows, check that this command's output contains `e050c3087a886d5f842b61935566d94dc825ce4c92dfffbf9dffff3993846c06`:
```bash
certutil -hashfile marksvc-sfdev-1.2.0.box SHA256
```

Or in Linux, 
```bash
sha256sum --check <<< "e050c3087a886d5f842b61935566d94dc825ce4c92dfffbf9dffff3993846c06  marksvc-sfdev-1.3.0.box"
```

# Create box metadata

Make a `marksvc-sfdev-1.3.0.box.json` file with content:
```json
{
  "name": "marksvc/sfdev",
  "versions": [{
    "version": "1.3.0",
    "providers": [{
      "name": "virtualbox",
      "url": "marksvc-sfdev-1.3.0.box",
      "checksum": "e050c3087a886d5f842b61935566d94dc825ce4c92dfffbf9dffff3993846c06",
      "checksum_type": "sha256"
    }]
  }]
}
```

# Incorporate new box version

Run 
```bash
vagrant box add marksvc/sfdev marksvc-sfdev-1.3.0.box.json
```

Verify by running the following from the `web-xforge` repository root directory. It should say it is the latest version, 1.3.0.
```bash
cd deploy/vagrant/sfdev
vagrant box update
```

You can probably then delete the downloaded `marksvc-sfdev-1.3.0.box` file and the created `marksvc-sfdev-1.3.0.box.json` file.