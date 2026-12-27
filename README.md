# KhoyaPaya

**Lost something on campus? Find it without searching through hundreds of messages.**

KhoyaPaya is an AI-powered campus lost-and-found platform designed to help students reconnect with their missing belongings.

> 🚧 **Status:** MVP under development  
> 🏆 **Buildathon:** Hacksmith Got Builders! Vol 1  
> 📂 **Category:** Campus & Community  
> 👤 **Participation:** Solo

## The Problem

Students frequently lose everyday items such as ID cards, earbuds, chargers, wallets and notebooks. Lost-and-found messages are often scattered across WhatsApp groups and noticeboards, making it difficult for owners and finders to connect.

## The Solution

KhoyaPaya brings lost and found reports into one place. Instead of relying entirely on manual searches, it aims to suggest relevant matches using item descriptions, photos, locations and dates.

## Planned MVP Features

- **Report a lost item:** Submit an item description, last known location, date and optional photo.
- **Report a found item:** Share a description, location and optional photo.
- **Browse reports:** View lost and found items in a centralized feed.
- **AI-powered matching:** Suggest potential matches even when reports use different wording for similar items.
- **Claim verification:** Allow the finder to verify ownership using a distinguishing detail before arranging a handover.

## How It Works

1. A student reports a missing item.
2. Another student reports a found item.
3. KhoyaPaya compares the available details and identifies potential matches.
4. The owner can request a claim and verify ownership with the finder.

An AI suggestion is not proof of ownership. The final handover should happen only after appropriate verification.

## Proposed Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React, Tailwind CSS |
| Backend | Node.js |
| Database | SQLite |
| AI | OpenAI API |
| Version control | Git & GitHub |

The stack may evolve during the buildathon to keep the MVP as simple and reliable as possible.

## Example

| Lost report | Found report |
| --- | --- |
| Black wireless earbuds lost near the library | Black earphones found in the library reading room |

The matching system should recognize that both reports could describe the same item, even though their wording differs.

## Development Roadmap

- [x] Define the problem and MVP scope
- [x] Initialize the GitHub repository and documentation
- [ ] Build the responsive user interface
- [ ] Implement lost and found reporting
- [ ] Add persistent report storage
- [ ] Integrate AI-powered matching
- [ ] Implement the claim verification flow
- [ ] Test the end-to-end experience
- [ ] Deploy the MVP and add the demo link

## Privacy and Safety

- Avoid publishing sensitive details such as full student ID numbers, addresses or personal contact information.
- Do not expose distinguishing ownership details publicly.
- Treat AI-generated matches as suggestions, not confirmations.
- Use a trusted campus collection point or another safe handover arrangement.

## Getting Started

The project is currently being initialized. Installation instructions, environment variables and the live demo link will be added once the application is runnable.

## Developer

**Piyush Kumar** — Solo participant  
GitHub: [@piyush00868](https://github.com/piyush00868)

---

Built for the campus community, one recovered item at a time.
