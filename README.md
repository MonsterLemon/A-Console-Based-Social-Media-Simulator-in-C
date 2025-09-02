
# SocialSimC: A Console-Based Social Media Simulator in C

## Description
SocialSimC is a simple console-based social media simulation project written in **C**.  
It demonstrates how **Data Structures** like **Queues, Stacks, Binary Search Trees (BSTs), and Linked Lists** can be applied in a fun, interactive environment.  

This project is perfect for beginners exploring C programming and data structure implementations through a real-life use case.

---

## Features
- **User Management**  
  - Register, Login, and Delete User Accounts  
- **Posts**  
  - Create posts with timestamps  
  - View all posts created by users  
- **Friend System**  
  - Send and accept friend requests  
  - View friend lists  
- **Messaging**  
  - Send private messages to friends  
  - Read messages received  
- **Undo System**  
  - Undo the last post, friend request, or message  
- **Data Structures Used**  
  - **Queue:** Friend requests, messages  
  - **Stack:** Undo actions  
  - **BST:** User profile management  
  - **Linked List:** User posts and friends  

---

## Tech Stack
- **Language:** C  
- **Platform:** Console / Terminal  

---

## How to Run
1. Clone this repository:  
   ```bash
   git clone https://github.com/your-username/SocialSimC.git
   cd SocialSimC
   ```
2. Compile the program:  
   ```bash
   gcc socialsim.c -o socialsim
   ```
3. Run the program:  
   ```bash
   ./socialsim
   ```

---

## Menu Options
```
1. Register
2. Login
3. Delete My Account
4. Create Post
5. Show All Posts
6. Send Friend Request
7. Accept Friend Request
8. Show Friends
9. Send Message
10. Read Messages
11. Undo Last Action
0. Exit
```

---

## Future Improvements
- Persistent data storage using files  
- Enhanced UI with colors and better formatting  
- Multiple friend request management  
- Friend request notifications  

---

## License
This project is open-source and available under the MIT License.  
