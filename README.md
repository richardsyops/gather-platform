# GATHER

GATHER is a browser-based event and community-planning prototype. Its interface brings an event overview, guest response controls, a group poll, and an event timeline into one experience.

## Run locally

This is a static front-end project. From the repository directory, start a local server:

```bash
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080).

## Experience

- Review the featured event and its schedule.
- Respond through the RSVP controls.
- View and participate in the group poll.
- Add items to the event timeline where the interface provides the control.
- Switch between light and dark themes.
- Explore the event experience at desktop and mobile widths.

## Project boundaries

GATHER is a front-end prototype, not a connected event-ticketing or invitation service. Do not treat displayed guest counts, poll results, event details, or responses as verified real-world attendance data. The repository does not document a production account system or shared event backend.

## Before extending the project

1. Test RSVP changes and poll voting in a browser.
2. Refresh the page and verify the actual persistence behavior.
3. Check that timeline additions validate empty input.
4. Test navigation, keyboard access, and narrow-screen layouts.
5. Keep demo event content clearly labelled.
