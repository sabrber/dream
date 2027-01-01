# How playing together works

## The plan

1. **No game server.** The site is one static page on GitHub Pages, and it stays that way. Players' browsers connect directly to each other with WebRTC, or through a public relay when a network blocks that.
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

## The long way round

Many mobile, school and office networks do not allow a direct line between two browsers. If none opens within about four seconds, the game also knocks through free public MQTT brokers (EMQX, HiveMQ and Eclipse), over a secure web connection, and uses whichever way opens first.

- Messages are encrypted with AES-GCM. The key and the channel name are made from the room code, so the relay cannot read the game.
- A five-letter code is not a strong secret. It is enough for a puppy game, but nothing private is ever sent.
- Poses are sent about 8 times a second instead of 15, and shown a little later to stay smooth.
- The same relays are used if the PeerJS broker cannot be reached.
- If the player who opened the room has the page in the background, their phone pauses it. Friends keep knocking for up to 50 seconds and get in when the page is opened again.

## What is sent

| What | How |
|---|---|
| Pose | 144 bytes, 15 times a second, only while a friend is in the same world: position, every joint, blinking, wet fur, and the toy being carried. Shown 150 ms late and blended, so it looks smooth |
| Profile | Name, breed, coat, what it wears, which world, catches |
| Ball or stick | Where and how it was thrown. Every screen plays the same throw |
| Catch | The first puppy there. If two arrive together, the earlier place in the room wins |
| Open world games | Invitations, the shared countdown, which step or ring each friend has reached, and finish times |
| Moon ball | Where it is and how it moves, sent by whoever touched it last. Every screen rolls it the same way. The last one to touch it also calls the goal |
| The light | Who holds it, with a number that goes up each time it changes paws, so a late message cannot undo a newer one |
| Floating steps | The host sends the time now and then, so moving steps are in the same place for everyone |
| The rest | Petting, five set messages, barks, rockets, firecrackers, countdown |

Names are cut to 16 characters and shown as plain text. Unknown message types, wrong sizes, impossible positions and floods of messages are dropped.

## Limits

- Players need to reach the PeerJS broker or one of the relays. These are free public services with no guarantee.
- With a direct connection, people in the same room could see each other's internet address.
- The sign-in page is decoration, not security. The room code is what keeps strangers out.
