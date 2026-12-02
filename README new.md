PAWAN ROY PORTFOLIO — GITHUB PAGES ZIP

UPLOAD
1. Download and extract this ZIP on your device.
2. Open your GitHub repository.
3. Choose Add file > Upload files.
4. Upload index.html and README.md (and the assets folder if you add your photo).
5. Commit changes.
6. In repository Settings > Pages, select Deploy from a branch, choose main and /(root), then Save.

PHOTO
The original photo was not available in this file-building session, so the page currently shows a photo placeholder.
To add your photo:
- Put your image in assets and name it pawan-profile.jpg.
- In index.html, find the <div class="portrait"> ... </div> block.
- Replace that whole block with:
  <div class="portrait" style="padding:0"><img src="assets/pawan-profile.jpg" alt="Pawan Roy" style="width:100%;height:100%;object-fit:cover"></div>

IMPORTANT ABOUT CHAT
The chat shown in this ZIP is a local preview only. GitHub Pages is static hosting and cannot securely run real private chat or admin deletion by itself.
To enable real guest chat (no email login), you must connect a Firebase project and configure Firebase Authentication (anonymous sign-in), Firestore, and secure database rules. Admin-only delete-for-everyone/block controls must be enforced by database security rules, not just hidden buttons in the webpage. This ZIP does NOT contain Firebase credentials or claim that live chat is already working.
Never put an admin password or private service-account key in index.html.
