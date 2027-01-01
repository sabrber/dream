# How playing together works

## The plan

1. **No game server.** The site is one static page on GitHub Pages, and it stays that way. Players' browsers connect directly to each other with WebRTC.
2. **Rooms.** One player opens a room and gets a five-letter code and a link. Up to six puppies fit in a room.
3. **Small and shared.** Only things friends do together are sent: how each puppy moves, thrown balls and sticks, petting, short messages, and the fireworks on New Year's Eve. Weather and wild animals stay separate on each screen.
4. **Free to roam.** Friends can be in different worlds. You see the ones who are where you are, and can follow the others.
5. **Safe by design.** Rooms are by invitation only. There is no free text chat, only five set messages. Everything that arrives is checked.
6. **Light enough for a phone.** Friends' puppies use fewer sparks, and the connection code is only downloaded when someone starts or joins a room.

## The connection

- [PeerJS](https://peerjs.com) 1.5.4 is loaded from jsDelivr with an integrity check. Its free public broker only introduces the browsers to each other. The room code is the address.
- The player who opens the room is the hub. Everyone else connects to the hub, which passes messages on.
- If the hub leaves, the next player opens the same room again and the others rejoin. This takes a second or two, or about half a minute if the hub vanished without saying goodbye.
- Removing a player also changes the room code.

## What is sent

| What | How |
|---|---|
| Pose | 144 bytes, 15 times a second, only while a friend is in the same world: position, every joint, blinking, wet fur, and the toy being carried. Shown 150 ms late and blended, so it looks smooth |
| Profile | Name, breed, coat, what it wears, which world, catches |
| Ball or stick | Where and how it was thrown. Every screen plays the same throw |
| Catch | The first puppy there. If two arrive together, the earlier place in the room wins |
| The rest | Petting, five set messages, barks, rockets, firecrackers, countdown |

Names are cut to 16 characters and shown as plain text. Unknown message types, wrong sizes, impossible positions and floods of messages are dropped.

## Limits

- Players need to reach the public broker, and their networks must allow direct connections. Some work and school networks do not.
- Players' devices connect directly, so people in the same room could see each other's internet address.
- The sign-in page is decoration, not security. The room code is what keeps strangers out.
