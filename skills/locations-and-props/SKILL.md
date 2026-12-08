---
name: locations-and-props
description: Create locations (scenarios) and props for AI video — the golden rule that locations, props and people are always generated separately, empty locations, one image per camera angle, reverse angles, multi-view prop sheets, cleaning up invented details, and lighting words to avoid. Use before generating any background image or object for a video shot.
---

# Locations and props

## The golden rule

- **Locations, props and people are ALWAYS generated separately. Only the video model puts them together**, inside the shot prompt.
- **Never generate an image that "prepares" the shot**: no location with the props already placed, no location with people in it, no "desk from above with the notebook and calculator on it".
  _Why:_ every time they were combined in an image they came out misplaced or at the wrong scale, and the video model then trusted the wrong image. The director had to repeat this rule several times — don't make anyone repeat it.
- Before generating any image, ask: *is this an empty place, a single prop, or a single person?* If it mixes two, don't generate it.
- **Need another framing of the same place** (e.g. the desk from above)? Ask the video model for it in the shot prompt, starting from the approved location + prop + character. A new location image is only for **a different place**.

## Locations

- **Empty**: no people, no added props — only what is naturally there.
- **One image per camera angle**, derived from the closest real/approved image. Name them `loc_<place>-<angle>` (`loc_office-glass-in`, `loc_office-glass-out`).
- **Clean up invented things with short edits** (Seedream / GPT Image edit): "Remove the person on the left. Keep everything else exactly the same." Soul-style models add people, doors, signs.
- **Don't mention things that must not exist** ("door", "window") — naming them makes them appear.
- **Remove text/signage in the wrong language or brand** with an edit on a clean plate (works well; see `editing-and-finishing` → patching).
- **Reverse angles (contraplano)**: when a new shot in an approved location would contradict it (e.g. the model dropped a cooker hood in the approved shot), shoot the *reverse* angle so the contradicting element is never visible. Make it with GPT Image from a frame of the approved shot + the original location.
- **Avoid shots that need hard reverse angles or exteriors** if you can stage around them; they fail most. When you need one (a view through a window, a façade), build the location image first with references of what must be seen through/behind it, and keep it close — far-away exteriors look fake.
- **Lighting words**: if the place has only artificial light (a warehouse), **never write "day" or "night"** in prompts — the model mixes them up. Describe the light sources instead.
- Soul Cinema (via MCP) requires a prompt and tends to reinterpret and darken; use a minimal "same room exactly as it is, empty, no people" prompt, or let the director drag-generate in the web UI.
- Format: decide the aspect ratio once (e.g. 21:9 for film) and use it for all locations. Don't change it unless the director says so.

## Props

- **Every prop that appears in video gets a multi-view sheet**: front, back, side and 3/4 on one image (neutral background).
  _Why:_ with only one angle, the video model invents the other sides when the camera or a hand turns the object.
- Generate props alone (Nano Banana / Seedream / GPT Image), then pass them as references in the shot.
- **Reuse what is already in the location** instead of making a prop (e.g. the desk phone already in the office image instead of a new phone prop).
- **In video prompts, only use objects that already appear in some reference image.** Any new object you name (food container, sticky notes, folders…) will be invented in weird ways. If a shot needs a prop, make the prop first.
- Name them `prop_<object>`.
