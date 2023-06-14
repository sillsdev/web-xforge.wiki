# Paratext Sync Process
<img src="https://docs.google.com/drawings/d/e/2PACX-1vQjPZcXN0p9cZRf6cV8SRmjPMlQhwlFIH9GvSrYmbMcdK93NXVHFUhkm0LEEXcQKsSwdO6eRHbUpPtB/pub?w=959&amp;h=651" alt="SF and PT synchronization process">

# Serval Sync Process
The Serval Sync process involves the interactions between the texts collection (Local Data), sf_project_secrets collection (Sync Data), and Serval (Remote Data). The valid states for data being present in this system could be defined as:

| Text Docs (Local Data) | Project Secrets (Sync Data) | Serval Data Files (Remote Data) | Sync State     |
|------------------------|-----------------------------|---------------------------------|----------------|
| Yes                    | Yes                         | Yes                             | Fully In Sync  |
| No                     | No                          | No                              | Does Not Exist |
| Yes                    | No                          | No                              | Not Yet Synced |
| No                     | Yes                         | Yes                             | Text Deleted   |

The following is a simplified flowchart describing the sync process for text docs to Serval:
![image](https://github.com/sillsdev/web-xforge/assets/8665431/131de68f-2e5b-443a-aa66-bbd470ff653d)

![sf-serval-diagram drawio](https://github.com/sillsdev/web-xforge/assets/7265309/92e144a8-240e-4102-a21d-b3c03c36bec6)
