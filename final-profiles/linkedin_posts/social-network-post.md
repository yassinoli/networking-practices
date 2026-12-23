# LinkedIn post — Social Network (ready to copy-paste)

Attach the 3 images in order: social-network-post-1.png, social-network-post-2.png, social-network-post-3.png
Before posting: replace [tag your teammates] with your teammates' LinkedIn tags, and tag Zone01 Oujda.

---

What does it really take to build a social network from scratch?

Not just posts — but privacy, groups, events, notifications and real-time chat, all working together.

As part of my learning journey at Zone01 Oujda, I explored that question by building a full-stack Social Network with my team [tag your teammates].

The stack: a Go backend with SQLite and database migrations, and a SvelteKit frontend — with WebSockets for real-time communication.

Some of the key features we built:

• Authentication with bcrypt-hashed passwords and cookie-based sessions
• Public and private profiles, with avatars, bios and personal information
• Posts and comments with real privacy controls: public, followers-only, or visible to a selected list of users
• A follow system with requests, accept/decline, and followers/following lists
• Groups with membership requests, invitations, group posts and events with RSVPs
• Real-time private and group messaging over WebSockets, with message history
• Notifications for follow requests, group invitations and events — plus image uploads and search

The biggest lesson? Privacy is not a feature you add at the end. Who can see what has to be designed into the architecture from day one — every post, profile and group depends on it.

Building this with a team of 5, across 71 commits, also taught me how real collaboration works: dividing features, reviewing each other's code, and keeping one shared codebase moving.

🔗 GitHub: https://github.com/yassinoli/social-network

#Go #Golang #SvelteKit #WebSockets #FullStack #SoftwareDevelopment #Zone01Oujda
