# **Repository Setup**
1. **Initialize Git Repository**  
   ```bash
   git init
   ```
2. **Link to Remote GitHub Repository**  
   ```bash
   git remote add origin <repo-URL>
   ```
3. **Set Up Local Configuration**  
   _(Run once per repo if global config is already set)_  
   ```bash
   git config user.name "Your Name"
   git config user.email "your.email@example.com"
   ```
4. **(Optional) Logout of GitHub on shared computers**  
   _(If another account is currently logged in, run the following to logout)_  
   ```bash
   git credential-cache exit
   ```
---

# **During Development**
1. **Check Status**  
   _(See current changes)_  
   ```bash
   git status
   ```

2. **Stage Changes**  
   _(Prepare to save all changes)_  
   ```bash
   git add .
   ```

3. **Commit Changes**  
   _(Save prepared changes locally, providing a message or description)_  
   ```bash
   git commit -m "Your meaningful message"
   ```

4. **Push to GitHub**  
   _(Send commits to remote repo to update it)_  
   ```bash
   git push origin <branch-name>
   ```
   > Default branch is usually `main`.  

---

# **Tips**  
- **Commit Often:** Small commits make it easier to track changes.
- **Meaningful Messages:** Always describe what was changed or fixed.  
- **Pull Before Push:** Stay updated with remote changes.  
   ```bash
   git pull --rebase origin main
   ```  

Keep this handy for smooth Git workflows! 🚀

# Avoid **``Commit`` - ``Push`` - ``Add``** or else:

![Git Meme](https://preview.redd.it/whenyoupushwithoutadd-v0-g5unybrt1drd1.png?auto=webp&s=27a6918230fa84294287eb7c0754f8b3a62c226b)