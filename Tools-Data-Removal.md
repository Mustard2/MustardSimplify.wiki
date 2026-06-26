# Data Removal

This tool removes object data blocks selected by the user (technically, only API-defined keys on any object and their data). Depending on the scene and the data blocks removed, the tool can greatly boost performance.

> [!CAUTION]
> This operation is highly **destructive**. In general, do not delete data blocks if you are unsure.

![Data Removal](https://github.com/user-attachments/assets/f5e763d3-587a-4da9-924a-92b2f36368d2)

> [!NOTE]
> Unfortunately it is not possible to know the size of a data block before deletion. It might need a bit of trial and error to see if deleting some data blocks is useful for a specific scene.
>
> A possible procedure: delete all possible data blocks and check if the FPS increases (an Undo can always be used to revert, but consider a backup first). If there is no boost in performance, no data block is impacting the scene.
