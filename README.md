<p align="center">
  <img src="assets/atashi-mark.png" width="96" alt="Atashi">
</p>

<h1 align="center">Atashi</h1>
<p align="center"><b>The AI office that puts the world's leading models on the same team.</b></p>

<p align="center">
  <a href="https://atashi.com.au">Website</a> ·
  <a href="https://atashi.com.au/desktop-app.html">Download Atashi Desktop</a> ·
  <a href="SETUP.md">Set it up with your own AI assistant</a> ·
  <a href="RELEASE-NOTES.md">What is new</a>
</p>

---

## So, what is this thing?

Picture an office where your team is already at their desks. Six colleagues, one for each colour: Red, Blue, Green, Pink, Purple and Yellow. You hand one of them a job, or hand the whole room a job and watch them split it up, check each other's work and pass it along.

That is Atashi. It is not a chatbot that forgets you the moment the window closes. Each agent keeps its memory, project by project, so tomorrow's conversation starts where today's stopped. You can watch the whole office in 3D.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/01-office-dark.png">
    <img src="assets/01-office-light.png" width="900" alt="The Atashi office: a team conversation on the left, and the six agents at their desks in a 3D office on the right.">
  </picture>
</p>

## Meet the team

<p align="center">
  <img src="assets/agents-six.png" width="900" alt="Agent Red, Agent Blue, Agent Green, Agent Pink, Agent Purple and Agent Yellow at their desks">
</p>

Agent Red leads the room and keeps everyone on the ask. Blue, Green, Pink, Purple and Yellow take the roles your project needs: researcher, writer, engineer, designer, analyst, planner, or any of 107 in the catalogue.

## What you can do together

**Talk.** Think out loud with one agent or the whole room, and come away with a plan or a document. If you would rather listen, they can speak their replies, and you can talk back with your voice.

**Work.** Hand the team a real piece of work on your own computer. With Atashi Desktop your agents run on your own Claude Code or Codex, in your own folders. They write code, build documents and run tools, and before they start they show you a plan card. Nothing in your folder changes until you press Approve.

**Rooms.** Every project gets a room. Put in the agents it needs and they keep the project's memory together. They bring in a teammate when the work calls for one, and a reviewer waits for the writer to finish before checking the work.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/02-room-dark.png">
    <img src="assets/02-room-light.png" width="900" alt="A room conversation in Atashi: the person asks the team to add roles, and Agent Red, Agent Blue and Agent Purple each reply in turn.">
  </picture>
</p>

**Any model.** Bring the Claude, ChatGPT or Gemini subscription you already pay for, or use Atashi's own metered plans. An agent keeps its role and its memory whichever model it runs on.

**Tools.** Connect ClickUp, pick a tool server from the catalogue (GitHub, Linear, Stripe and more), or add your own tool server in Atashi Desktop. Slack, Gmail and Google Drive are coming soon. Connecting tools needs a paid plan. Some tools belong to a role: the Robotics team is built around a drone simulator and ROS 2.

## See it work

A team of Atashi agents took a drone from an idea to a flight in a simulator, on camera, in one session: the plan, the code, three flights in three different worlds, and a landing with the motors off. Watch it below. It is on our Instagram too. It was filmed on a Linux computer set up for it, and making that setup easy for everyone is next.

https://github.com/user-attachments/assets/573dd822-4701-4f2b-97f0-1111d71fdae8

## Get started in five minutes

1. Open https://atashi.com.au and create your account. The Free plan needs no card, and Pro is free for your first seven days.
2. For work on your own files, download Atashi Desktop for Windows, macOS (Macs with an Apple chip) or Linux from https://atashi.com.au/desktop-app.html. Check the SHA256 shown beside the download before you open it. Work mode in the desktop app comes with ProMax and UltraPro, or with Intern on your own AI; the Free and Pro plans do not include it.
3. Already use Claude Code? Open [SETUP.md](SETUP.md), copy the prompt and paste it in. It walks you through the install and asks before each step.
4. Open a room, add the roles you need, and give the team its first job.

The Robotics team, which flies a simulated drone and works with robot software, needs Linux (we test on Ubuntu) with the Gazebo simulator and ROS 2 set up. On a brand new computer its robot tools do not start yet; that is the next thing we are fixing.

## A few honest things before you install

- **Get it from the right place.** The download page is always the source of truth for the current version and its checksum. This page never repeats a checksum, so nothing you read here can go out of date.
- **Windows will show a warning.** The Windows build is not code signed yet. Only carry on if the file came from the download page or this repository's Releases, and its checksum matches.
- **A Mac may ask once.** The Mac app is signed and notarised by Apple, so it opens like any other Mac app. The first time you open it, your Mac may ask you to confirm once, because it came from the internet. Only carry on if the file came from the download page or this repository's Releases, and its checksum matches.
- **Updates are your call.** Atashi never installs an update by itself. The app tells you when a new version is out, and you come back to the download page.
- **Work happens on your terms.** It runs only with your consent, in the folder you choose, on the engine you choose. Atashi Desktop blocks its agents from your assistant's own sign in and key files in the usual ways. Read each plan before you press Approve.
- **No source code here.** This repository holds the setup instructions and the release files.

## Who we are

Atashi.com.au Pty. Ltd., Sydney, Australia. We build Atashi with our own agents on our own platform. Questions or problems: write to engineering@atashi.com.au, or use the contact details on https://atashi.com.au.

Atashi is an independent product. It is not made by, endorsed by or partnered with Anthropic, OpenAI, Google or any other AI company whose assistant you may choose to use with it.
