Before MVP:
- test E2E and code exchange for correctness
- test access
- add email reading capability:
    - generic-call API via ABC
    - filter to last calendar week, last in thread, from others
    - filter via classifier whether email needs response
- get drafting working (use both text of final email & attachments to generate)
- get email saving/drafting/sending working
- make a decent enough UI (probably still going to suck)
- write the install script
- add option to backup/load data (uuid, json, cur pubkey)

After MVP:
- change E2E to post-quantum algorithms (ML-KEM establishing a shared AES256 key)
- allow reads to local files (configured in config.json) and writes to special agent directory (temp files, new attachments, etc)
- allow multiple workspaces & use decision model to switch between them by name
- allow back-reading (reading back in the conversation) if needed
- allow cross-reading (reading other emails with the same user CC'd) if needed
- improve UI