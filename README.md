# Chat app: server

The back end of a real-time one-to-one chat app (a personal learning project, 2024). The web client is in
[chat-app-client](https://github.com/oussama-el1/chat-app-client).

**Stack:** Node.js · Express · Socket.IO · MongoDB (Mongoose) · JWT · Mailgun

## What it does

- **Accounts (REST, `/auth`):** register with an email one-time code (OTP), log in with a JWT, forgot and
  reset password.
- **Users (REST, `/user`, logged in):** update your profile, list users, friend requests and friends.
- **Real time (Socket.IO):** send and accept friend requests, start a conversation, load its messages, and
  send text messages that both users receive instantly; online/offline status.
- **Hardening:** Helmet, rate limiting, request size limits and input sanitising.

Not finished: sending files in a conversation (the `file_message` event is a stub).

## Run it locally

```sh
npm install
cp config.env.example config.env     # then fill in MongoDB, JWT and Mailgun settings
npm start                            # http://localhost:3001
```

```
server.js       HTTP + Socket.IO server and the real-time events
app.js          Express app: security middleware and routes
routes/         /auth and /user
controllers/    auth (JWT, OTP, password reset) and users
models/         user, friend request, one-to-one conversation
services/       Mailgun email
```
