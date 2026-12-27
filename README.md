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

## Tech Stack

| Component | Technology |
| --- | --- |
| Frontend | React + TypeScript |
| Styling | Tailwind CSS |
| Frontend build tool | Vite |
| Backend | Serverpod (Dart) |
| Database | PostgreSQL |
| Item matching | OpenAI API |
| Hosting | Serverpod Cloud |
| Version control | Git & GitHub |

## Deployment Plan

The buildathon requires deployment on **Serverpod Cloud**. KhoyaPaya will serve the React app and its REST API from the same Serverpod project, so students and judges can open the demo in a browser.

1. Build the React frontend with Vite and include the compiled files in the Serverpod web server's deployment package.
2. Create a Serverpod Cloud project with PostgreSQL enabled. Store the OpenAI API key as a server-side secret.
3. Deploy the frontend and backend together. Check that the live site loads and that the browser can reach the API.
4. Test the full flow on the live site using sample reports. Check that reports persist after a refresh, review a suggested match, and complete a claim before sharing the demo link.

## Example

| Lost report | Found report |
| --- | --- |
| Black wireless earbuds lost near the library | Black earphones found in the library reading room |

The matching system should recognize that both reports could describe the same item, even though their wording differs.

## Development Roadmap

- [x] Define the problem and MVP scope
- [x] Initialize the GitHub repository and documentation
- [ ] Deploy a minimal React page and test an API request on Serverpod Cloud
- [ ] Build the responsive user interface
- [ ] Implement lost and found reporting
- [ ] Store reports in PostgreSQL
- [ ] Integrate AI-powered matching
- [ ] Implement the claim verification flow
- [ ] Deploy the MVP to Serverpod Cloud and test the live reporting, matching, and claim flows
- [ ] Add the verified demo link to this README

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
