<div align="center">

# 👋 Hi, I'm Khalid Helmy

### 🚀 Software Engineer | Backend Developer | Node.js | NestJs | Microservices 
[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=22&duration=3000&pause=1000&color=F75C7E&center=true&vCenter=true&width=750&lines=Backend+Software+Engineer;Building+Scalable+Backend+Applications;Node.js+%7C+TypeScript+%7C+NestJS;Microservices+%26+Distributed+Systems;APIs+%7C+Databases+%7C+System+Design)](https://github.com/khalidhelmyg)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/khalid-helmy)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/khalidhelmyg)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:khaledhelmyelkefafy@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-6E56CF?style=flat&logo=vercel&logoColor=white)](https://khalidhelmy.lovable.app/)

</div>

---

## 💼 About Me

I'm a passionate **Software Engineer** and **Backend Developer** currently working at **Md Soft**. I specialize in building scalable, high-performance applications using modern technologies. As an IT student, I'm constantly exploring and mastering new tools and frameworks to stay at the cutting edge of development.

- 🔭 **Currently Working**: Backend Development at **Md Soft**
- 🌱 **Currently Learning**: Advanced System Design
- 💬 **Ask Me About**: Node.js, Express.js, NestJS, WebSockets, MongoDB, PostgreSQL, GraphQL, Angular, Microservices, Kafka, Redis, Docker
- 📍 **Location**: Cairo Egypt
- 📧 **Email**: khaledhelmyelkefafy@gmail.com
- 🎯 **Goal**: Building elegant, maintainable, and scalable solutions

Open to:  Software Engineer · Backend Engineer · Full-Stack Engineer roles.

---

## 📊 GitHub Stats

<div align="center">

![GitHub Profile Summary](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=khalidhelmyg&theme=github_dark)

![GitHub Streak](https://github-readme-streak-stats.herokuapp.com/?user=khalidhelmyg&theme=github-dark-blue&hide_border=true)

</div>

---

## Featured: nestjs-realtime-sdk

<p>
  <a href="https://www.npmjs.com/package/nestjs-realtime-sdk"><img src="https://img.shields.io/npm/v/nestjs-realtime-sdk?style=flat-square&logo=npm&label=npm" alt="npm version"/></a>
  <a href="https://www.npmjs.com/package/nestjs-realtime-sdk"><img src="https://img.shields.io/npm/dm/nestjs-realtime-sdk?style=flat-square&label=downloads" alt="npm monthly downloads"/></a>
  <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT license"/>
</p>

A NestJS module for one-to-one audio and video calling over WebRTC and Socket.IO, so a team can own its calling backend instead of paying for ZEGOCLOUD or Agora. It handles the call state machine, signaling, presence and push notifications, with pluggable storage so there is no database or platform lock-in. Used in production at MD Soft.
### Installation

**Install via npm**

```bash
npm install nestjs-realtime-sdk
```

```ts
RealtimeCallingModule.forRootAsync({
  imports: [CallPersistenceModule],
  useFactory: (repo: CallRepository, notify: CallNotificationService) => ({
    callRepository: repo,
    notificationService: notify,
  }),
  inject: [CallRepository, CallNotificationService],
});
```

**Design decisions**

- **Explicit call state machine:** ringing → active / rejected / ended. Invalid transitions are rejected, and calls are cleaned up automatically when a user disconnects.
- **Optimistic locking:** concurrent accept-call races are resolved with version fields instead of ad-hoc checks.
- **Pluggable ports:** persistence and push notifications are interfaces (`ICallRepository`, `INotificationService`), so the SDK has no database driver, FCM SDK, or platform lock-in.
- **Signaling relay:** offer, answer, and ICE payloads are forwarded unmodified and never logged.
- **Strict TypeScript:** typed events, payloads, and errors, for NestJS 11.

**Production notes it covers:** TURN servers for users behind symmetric NAT, authenticating `userId` before the socket handshake, explicit Socket.IO CORS, and a Redis adapter for multi-instance deployments.

> The source is private. Docs and examples ship inside the package.

**Write-ups:** *What a Video Call Backend Actually Does* (Medium)

---
## Tech Stack## Tech Stack

### Languages
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
*Academic foundation:*
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

### Backend
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white)

### Frontend
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![EJS](https://img.shields.io/badge/EJS-B4CA65?style=flat-square&logo=ejs&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

### Databases & Messaging
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase%20(FCM)-FFCA28?style=flat-square&logo=firebase&logoColor=black)

### Infrastructure & Observability
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Kong](https://img.shields.io/badge/Kong-003459?style=flat-square&logo=kong&logoColor=white)
![Consul](https://img.shields.io/badge/Consul-F24C53?style=flat-square&logo=consul&logoColor=white)
![Sentry](https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

### Cloud & Tools
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)

---
## 💬 Let's Connect!

I love connecting with developers, tech enthusiasts, and anyone interested in building amazing things. Whether you want to discuss tech, collaborate on projects, or just chat:

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/khalid-helmy)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/khalidhelmyg)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:khaledhelmyelkefafy@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-6E56CF?style=flat&logo=vercel&logoColor=white)](https://khalidhelmy.lovable.app/)

</div>
