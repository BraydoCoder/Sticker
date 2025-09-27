# Product Requirements Document: Sticker Click Website

## Overview
This project is for a simple interactive website. The main feature is a large white box (the "playground") where users can click and place stickers. Stickers should appear exactly at the click location and cycle through four different types in order. To avoid confusion, the white box should display instructions until the user clicks for the first time.

## Goals
- Provide an obvious interactive area for users (the white box).
- Allow stickers to be placed at the locations where users click.
- Ensure stickers cycle through 4 different images in order, looping back after the 4th.
- Make it clear to the user what they should do by showing instructions.

## User Stories
- As a user, I want to see a visible white box so I know where to click.
- As a user, I want to see clear instructions inside the box so I know what action to take.
- As a user, I want to click anywhere inside the box and have a sticker appear exactly at my click position.
- As a user, I want the stickers to change to the next type each time I click.
- As a user, I want the stickers to loop back to the first type after the fourth.

## Functional Requirements
1. **White Box (Playground)**
   - A large, bordered area should appear on the webpage.
   - Inside the box, show the placeholder text: "Click anywhere to place a sticker!" in light gray.
   - Instructions disappear after the first click.

2. **Click-to-Place**
   - When the user clicks, place a sticker at the exact (x, y) location.
   - The first click should also remove the instructions.

3. **Sticker Types**
   - There are 4 sticker images (e.g., 🐱, 🍕, 🚀, 🌸).
   - Stickers appear in a cycling order: 1 → 2 → 3 → 4 → 1 → …

4. **Repeat Behavior**
   - After the fourth sticker, the cycle restarts.

## Acceptance Criteria
- A clear white box is visible when the user loads the webpage.
- The white box displays instructions: "Click anywhere to place a sticker!" before the first click.
- Clicking inside the box removes the instructions and places sticker type 1 at the clicked location.
- Each new click places the next sticker type.
- After the fourth click, the cycle restarts from the first sticker.
- Stickers always appear at the exact spot of the click within the box.

## Definition of Done
- Users can interact with a white box by clicking on it.
- Stickers appear on each click and cycle through 4 types.
- Users understand the interaction immediately because of the visible instructions.
