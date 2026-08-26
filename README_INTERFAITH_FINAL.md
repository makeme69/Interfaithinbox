Interfaith Messenger final implementation
=============================================

Base: current project supplied by the user.

Implemented/fixed:
- Dark responsive chat/list UI matching the supplied mobile references.
- Private 1-to-1 chat header/menu, media, voice, camera capture and read/delivery ticks.
- Persistent Firebase block/unblock state with BLOCK/UNBLOCK menu switching.
- Blocked contacts cannot send messages or start calls.
- Owner/member group menu permissions and functional member management, DP/name/type changes, exit/delete.
- Group message read receipts.
- Updates/Status interface with stories, viewed/unviewed state, gallery upload, real camera capture and delete.
- Public groups tab and join/create flow retained.
- Removed duplicate nested source folders and junk project files from the supplied archive.
- Preserved Firebase and Cloudinary configuration.

Run:
  npm install
  npm start

The project does not include node_modules.
