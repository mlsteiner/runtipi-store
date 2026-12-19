# Printstash

## From model library to printer
A self-hosted 3D printing workspace. Keep models from local folders, NAS, and S3 in one library, preview meshes and G-code, plan costs and filament, and send tested revisions to your printers.

## Features
-   __Build your library.__ Upload files and archives (ZIP, 7z, RAR, TAR), review browser captures, and index existing files in place. Organize models with collections, tags, favorites, and saved views. Optional AI search supports local models and compatible inference servers.
-   __Keep track of what works.__ Preview meshes and G-code layers, compare slicer settings, and mark known-good revisions for the next print.
-   __Plan and run prints.__ Estimate per-piece material and machine costs, reuse margin and tax templates, and queue copies across printer groups. Track print outcomes and filament use. Printer actions vary by integration.
-   __Run it on your own infrastructure.__ Manage access with user permissions, API keys, and OIDC. Use verified backups, file audits, and trash recovery. Keep separate backups of originals on Library sources.

__PrintStash does not slice models or verify that G-code is safe for your printer.__ STL, 3MF, OBJ, GLB/glTF, PLY, Rhino 3DM, FBX, STEP/STP, DXF, G-code, and .bgcode are accepted; DXF has no preview, and BGCODE conversion has limits. Print queues use plain-text G-code. Material or nozzle mismatches block automatic routing; unknown material state does not.