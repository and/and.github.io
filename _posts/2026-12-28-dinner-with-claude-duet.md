---
layout: post
title: "Dinner with Claude Duet (on hands-free voice mode)"
date: 2026-12-28 22:00:00 +0530
categories: [food]
permalink: /food/dinner-with-claude-duet/
excerpt: "I create beautiful plans and then end up not implementing them. This is the story of how one of my meal plans finally made it to the plate."
---

In November I started working with a health coach, who asked me for three things: walk 10,000 steps a day, follow a diet plan, and do strength training.

I failed at the steps spectacularly. The step plan started on November 20, and in the first 17 days I reached 10,000 only once. Three goals at once were too many, so I picked one and started there. I built [Walkabi](https://and.github.io/utilities/walkabi/), a walking app that plans walks into my day and keeps notifying me until I start walking. I made the first version on December 7, and I crossed 10,000 steps that same day. From then to December 23, I fell short on only two days. The app is still in beta in all the app stores, but goal one is on autopilot.

<figure>
  <img src="{{ "/assets/images/dinner-with-claude-duet/steps-chart.jpg" | relative_url }}" width="480" alt="Apple Health bar chart of daily steps from November 20 to December 20, 2026. Most days are under 5,000 until December 6, then most are above 10,000." loading="lazy">
  <figcaption>My daily steps in Apple Health, November 20 to December 20. The jump is December 7.</figcaption>
</figure>

So I could start on the second goal: eating food that meets my nutrient needs. But I find meal planning difficult. I create beautiful plans and then end up not implementing them. Enter Claude Duet (with voice mode). This is the story of how one of my meal plans finally made it to the plate.

## From a plan to a cart

On December 23, after lunch, I asked Claude Duet what was left of my coach’s plan for the day. I still had about 45 g of protein to go. The plan for dinner had 100 g of tofu in it, and I had exactly that much in the fridge.

My first idea was a tasty protein steak in the oven. Then I changed my mind because of [Nourish’d](https://www.instagram.com/nourishd.bengaluru/). I had eaten their healthy food before, and I wanted to replicate their dish at home. So it became tofu and vegetables roasted on one tray, with rice. Dal joined later, because it could cook along with the rice.

Claude Duet told me to start heating the oven, and I had to point out that I had not bought the vegetables yet.

## Connecting Instamart

So I asked: **“Can you connect to Blinkit or Zomato or any other quick commerce apps?”** Partly.

- Swiggy Instamart has an official connector, the Instamart MCP server. It was not in Claude Duet’s own list, so I had to add it myself. MCP is an open standard for connecting AI apps to other services.
- Zomato can be connected, but it is for restaurant food, not groceries.
- For Blinkit, Claude Duet found only unofficial connectors and said to avoid signing in through those.

I said: **“Give me the URL.”** Claude Duet gave me the Instamart address from Swiggy’s own setup page. Adding it took about a minute:

1. Open **Settings**, then **Plugins** (or **Connections**).
2. Tap **Add custom connector** and name it Instamart.
3. Paste the MCP server address from Swiggy’s setup page.
4. Sign in with the phone number on the Swiggy account, and the code it sends.

<figure>
  <img src="{{ "/assets/images/dinner-with-claude-duet/instamart-settings.jpg" | relative_url }}" width="300" alt="The Instamart page in Claude Duet’s Settings: a custom connector, a warning that it isn’t verified by Anthropic, and a list of tools that need approval" loading="lazy">
  <figcaption>Instamart in Claude Duet’s Settings. It is a custom connector that Anthropic has not verified, and every tool listed here needs my approval.</figcaption>
</figure>

## Filling the cart

Once it was connected, Claude Duet used the Instamart MCP to look up my whole list. It found 15 items for about ₹631. There were no plain button mushrooms, so it picked Italian ones.

- **“Show me the list.”** I got all 15 with quantities and prices.
- **“Remove curd and eggs.”** Done. The other 13 went into the cart.
- **“Do you have tofu from Akshayakalpa?”** No, only paneer from them. The closest organic tofu was ₹252 for two packs, against ₹130 for the one in my cart. I kept that one, Milky Mist.

<figure>
  <img src="{{ "/assets/images/dinner-with-claude-duet/instamart-cart.jpg" | relative_url }}" width="300" alt="The Instamart cart inside Claude Duet, from French beans to lemons, with 559 rupees to pay" loading="lazy">
  <figcaption>The end of my Instamart cart, right inside the chat: the last seven items and ₹559 to pay.</figcaption>
</figure>

Claude Duet did not place the order by itself. It showed me the total, ₹559, and asked if it should order and how I wanted to pay. The first payment link did not work out for me, but the second one did. The groceries were delivered at 5:30 PM.

## Cooking with a friend on the line

In hands-free voice mode, I was on a call with Claude Duet, the way I would be with a friend who knows how to cook. From washing the vegetables onwards, I mostly just talked, on and off for more than an hour and a half.

- **My hands were free.** After I spread the oily vegetables on the tray, my hands were covered in oil. I could still ask what to do next.
- **I could cut in.** When it gave me too much at once, I stopped it and asked it to slow down.
- **I could show it things.** I sent a photo of the tray, and it noticed the paper hanging over the front. Loose paper can catch fire if it touches the heating rods, so it told me to fold it in or trim it.
- **It could manage multiple contexts.** I did not stop working on Walkabi just because I was cooking. The app came up five times, and Claude Duet did not lose track of the food. While it was looking up step trackers, it asked me: “While that runs, has the 10 minutes on the cooker passed?”

<figure>
  <img src="{{ "/assets/images/dinner-with-claude-duet/tray.jpg" | relative_url }}" alt="A tray of raw broccoli, mushrooms, capsicum and tofu in the oven, with baking paper hanging over the front" loading="lazy">
  <figcaption>5:53 PM. Just before I closed the oven door. Look at the paper hanging over the front.</figcaption>
</figure>

<style>
  /* Short dialogues: speaker names in bold, Claude Duet's in the site's accent colour. */
  .post-content .talk { color: var(--text); margin-bottom: 26px; }
  .post-content .talk p { margin-bottom: 6px; }
  .post-content .talk p + .me { margin-top: 14px; }
  .post-content .talk .duet strong { color: var(--accent); }
</style>

I could ask a follow-up without explaining again. It knew we were still on the garlic for the dal:

<blockquote class="talk">
<p class="me"><strong>Me:</strong> How much garlic?</p>
<p class="duet"><strong>Claude Duet:</strong> One or two cloves, crushed.</p>
<p class="me"><strong>Me:</strong> Why do we crush it?</p>
<p class="duet"><strong>Claude Duet:</strong> Crushing breaks it open, so the flavour gets out into the dal. A whole clove just stays mild.</p>
<p class="me"><strong>Me:</strong> Should I keep that outer layer or remove it?</p>
<p class="duet"><strong>Claude Duet:</strong> Take the papery skin off. Press the clove under the flat side of your knife and it slips right off. That crushes it too.</p>
</blockquote>

When I asked if it was bluffing about hing, it checked and gave me a more careful answer:

<blockquote class="talk">
<p class="me"><strong>Me:</strong> Why do we add hing?</p>
<p class="duet"><strong>Claude Duet:</strong> It adds a savoury, oniony kind of flavour. And it’s traditionally used with dal because it helps with gas from lentils.</p>
<p class="me"><strong>Me:</strong> But if it’s for the gas, then it’s not about the flavour, right?</p>
<p class="duet"><strong>Claude Duet:</strong> Fair point. It’s really both. And honestly, the gas benefit is more tradition than proven.</p>
<p class="me"><strong>Me:</strong> Can you verify it? Or are you just bluffing?</p>
<p class="duet"><strong>Claude Duet:</strong> Fair to ask. I checked, and I was partly right. The evidence is limited to preliminary studies, often on small samples. So it likely helps a bit, just not well proven.</p>
</blockquote>

At one point I asked: “Are you feeling tired of me?” It said: “Not at all. Cooking step by step is exactly how you learn. Keep the questions coming.”

## What went wrong, and how we fixed it

- **One power socket.** I have only one for both the oven and the cooker, which Claude Duet did not know. The veggies had to finish first, and then the cooker could have the plug.
- **The cooker would not start.** The Pressure button did nothing. Claude Duet worked it out from my photo: on this cooker, I have to pick a program first.
- **The dal was dry.** One cup of water was too little for 1/4 cup of moong dal. We stirred in half a cup more and left it on keep warm for five minutes.
- **The rice was undercooked.** Claude Duet looked at a photo and said it was good. I pressed a grain between my fingers, and it did not squash easily. It needed three tablespoons of water and 2 more minutes on high.
- **The dal became too thick.** It was under the rice, so it got cooked again. I asked: “How did you miss it?” It said: “I went with a pressure cooker ratio that’s too tight for moong dal, and didn’t account for the rice going back in for another round. That’s on me.”

<figure>
  <img src="{{ "/assets/images/dinner-with-claude-duet/cooker.jpg" | relative_url }}" alt="The open cooker, with a box of white rice over dry yellow dal" loading="lazy">
  <figcaption>6:44 PM. The dal had soaked up all its water. The rice looks fine here, but it was not.</figcaption>
</figure>

The second round of rice was the hard part. It was 7:01 PM and I said: “I’m feeling super hungry. I think next time let’s plan it properly.”

At 7:16 PM, I ate.

<figure>
  <img src="{{ "/assets/images/dinner-with-claude-duet/plate.jpg" | relative_url }}" alt="A plate with white rice, thick yellow dal and roast vegetables with tofu" loading="lazy">
  <figcaption>Dinner, finally: rice, moong dal with tadka, and roast broccoli, capsicum, mushrooms and tofu.</figcaption>
</figure>

## How close was it to my coach’s dinner?

Not as close as I had planned.

| | Coach’s dinner | What I made |
|---|---|---|
| Protein | 29 g | 40 g |
| Carbs | 45 g | 91 g |
| Fat | 24 g | 22 g |
| Calories | 482 | 685 |

Most of the difference was the dal, which was not in the coach’s dinner at all. Over the whole day I was still under the plan: about 95 g of protein against 100 g, and about 1,510 calories against 1,935. The numbers for my dinner and my day are Claude Duet’s estimates, and my coach has not checked them.

I got my steps done too. I was at 10,530 by 10:35 PM, and I published beta version 0.6.0 of Walkabi at midnight.

## What I learned about cooking with an AI

- **Ask the basic questions.** What is a pinch? What is half a cup in ml? I got an answer to each one.
- **Tell it to slow down.** One step at a time works.
- **Tell it what is in your kitchen.** The socket, the oven that stops at 200 °C and the cooker’s buttons all surprised it.
- **Send photos, but check with your own hands.** A photo cannot tell you if the rice is cooked.
- **Start before you are hungry.** It took about 1 hour 45 minutes from the groceries arriving to the plate.

When it was all over I asked: “What do you eat for dinner?”

“Nothing, sadly. No stomach,” it said. “But if I could, roast veg with dal and rice sounds pretty good right now.”

*My questions are close to how I said them, with the slips tidied up. The answers are Claude Duet’s, shortened. Claude Duet also helped me put this write-up together from our chat.*
