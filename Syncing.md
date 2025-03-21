# Introduction

# Main syncing process

![image](https://github.com/user-attachments/assets/b80ba841-a7b5-4ef5-bb1d-617f0957d367)

<details>
<summary>Diagram code</summary>

```
participant "App" as A
participant "Cloud" as C

A -> C: 1. Request manifest file

activate A

C --> A: 2. ""manifest""
A -> A: 3. Compare manifest hashes

alt hashes are equal
  note over A, C: Synced
end

loop for each in poems
  A -> A: 1.4. ""poemsToDownload"" (names not in local manifest)
  A -> A: 1.5. ""poemsToUpload"" (names not in remote manifest)
  A -> A: 1.6. ""poemsToMerge"" (names in both places)
end

A -> C: 1.7. Upload ""poemsToUpload""
A -> C: 1.8. Request ""poemsToDownload"" and ""poemsToMerge""
C --> A: 1.9. ""poems[]""
A -> A: 1.10. Filter out ""poemsToMerge"" from ""poems[]""
A -> A: 1.11. Filter out poems with different hashes

loop for each in filtered poemsToMerge
  A -> A: 1.12. Merge
  A -> A: 1.13. Update hash of the poem in the manifest
  A -> A: 1.14. Save to local file system
  A -> C: 1.15. Upload
end

A -> A: 1.16. Update manifest
A -> C: 1.17. Upload manifest

deactivate A
```

</details>

# When no manifest found in cloud provider

![image](https://github.com/user-attachments/assets/dbb28cf6-48ae-41a9-9677-36725ecabd87)


<details>
<summary>Diagram code</summary>

```
participant "App" as A
participant "Cloud" as C

A -> C: 1. Request manifest file

activate A

alt No manifest
  C --> A: 1.1. "No manifest found"
  A -> C: 1.2. List poems in PokeBook folder
  C --> A: 1.3. ""poemNames[]""
  
  loop for each in poemNames
    A -> A: 1.4. ""poemsToDownload"" (names not in local manifest)
    A -> A: 1.5. ""poemsToUpload"" (names not in ""poemNames[]"")
    A -> A: 1.6. ""poemsToMerge"" (names in both places)
  end
  
  A -> C: 1.7. Upload ""poemsToUpload""
  A -> C: 1.8. Request ""poemsToDownload"" and ""poemsToMerge""
  C --> A: 1.9. ""poems[]""
  A -> A: 1.10. Filter out ""poemsToMerge"" from ""poems[]""
  
  loop for each in poemsToMerge
    ref over A, C: 1.11. Merge
  end
end
```

</details>