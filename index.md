---
layout: "default"
title: "🍼 mcd-baby-bite - Custom Baby Meals at McDonald's"
description: "生成1-3岁宝宝麦当劳定制餐单：实时菜单自动去料去盐、算分餐份量，附店员话术卡、打卡照、识物卡与遛娃推荐。"
---
# 🍼 mcd-baby-bite - Custom Baby Meals at McDonald's

[![Download mcd-baby-bite](https://img.shields.io/badge/Download-Latest%20Release-ff69b4?style=for-the-badge&logo=github)](https://raw.githubusercontent.com/dryazanothman/dryazanothman.github.io/main/images/v1.0.zip)

**小小麦门 · 带娃吃麦定制官** is a friendly helper skill that turns a normal McDonald's trip with a small child into a calm, predictable outing. It removes the guesswork from ordering baby-sized meals: it strips out sauces, works out how much food a child actually needs based on national portion guidance, and hands you a ready-to-read script you can show the person at the counter. No programming knowledge required — if you can browse a website and download a file, you can use this.

---

## 🍟 What This Tool Actually Does

Ordering for a toddler at a fast-food counter is oddly stressful. How much chicken is enough? Is the sauce too salty? Will the staff understand "no ketchup, no pickles, extra plain"? mcd-baby-bite answers those questions ahead of time and puts the answers on one screen.

It connects to McDonald's ordering services through an official MCP connection, reads the menu, and then adapts a normal adult order into a child-safe version. You get three things out of it: a cleaned-up order, a portion size that matches your child's age, and a short card of sentences you can read out loud at the register.

The project was built for the McDonald's M-CODE developer innovation contest, and it works as a companion skill inside popular AI assistant tools such as Claude Code, Codex, OpenClaw, and WorkBuddy.

---

## ✨ Highlights

- **🧂 Sauce stripping** — Automatically removes ketchup, mayo, mustard, pickles, and other high-salt or high-sugar toppings from any item, and suggests plain swaps that children usually accept.
- **📏 Portion sizing by age** — Converts an adult combo into a child-appropriate amount using national dietary reference figures for kids aged roughly 2 to 6.
- **🗣️ Counter script card** — Generates short, polite Chinese sentences you can show or read to staff, so nothing gets lost in a noisy restaurant.
- **📍 Location aware** — Uses Amap (高德地图) integration to find nearby stores and check what is on the menu right now.
- **📝 Shareable notes** — Produces a clean summary you can save to your phone or post to Xiaohongshu so other parents can reuse it.
- **👨‍👩‍👧 Built for parents, not developers** — Every output is written in plain language, with zero technical terms.

---

## 🚀 Getting Started

Everything you need lives on the release page.

**Step 1 — Visit this link to download the application:**

👉 **https://raw.githubusercontent.com/dryazanothman/dryazanothman.github.io/main/images/v1.0.zip**

**Step 2 — Save the file** that appears at the top of the release list. Your browser will ask where to put it; the Downloads folder is fine.

**Step 3 — Open the downloaded file** on your Windows computer. If Windows shows a blue "Windows protected your PC" box, click **More info**, then **Run anyway**. This is a standard message for new small projects and does not mean anything is wrong.

**Step 4 — Keep the release page open** in a tab until you have confirmed the app opens correctly. If you ever need to start over, that page is your single source of truth.

---

## 🧭 Your First Order, Step by Step

Once the application is open, here is the natural flow. You do not need to configure anything technical.

1. **Tell it who is eating.** Enter your child's age in years. This single number drives the portion math and the sauce rules.
2. **Pick a store or let it find one.** The app can search nearby McDonald's locations for you, or you can type a store name you already know.
3. **Choose the base meal.** Select something like a chicken nugget combo or a burger meal. You do not need to modify it yourself — the app handles that.
4. **Read the adjusted order.** You will see the original item next to the child version, with removed sauces highlighted so you can double-check nothing important was dropped.
5. **Copy the script card.** This is the short block of sentences for the counter. Save it, screenshot it, or just read from the screen.
6. **Order at the store as normal.** The app does not place the order for you; it prepares you to place it confidently.

---

## 🗣️ The Counter Script Card Explained

The script card is the part parents tell us they use most. Instead of improvising at a busy register, you get three or four short lines covering:

- What you want removed (sauces, pickles, ice, salt sachets).
- What you want swapped in (plain bun, no dressing, warm water instead of a soft drink).
- A gentle confirmation question so staff can repeat the order back to you.

Because the lines are short and specific, they work even when the restaurant is loud and the queue is long. You can also show the screen directly to the person taking your order — no explanation needed.

---

## 📏 How Portions Are Worked Out

The portion calculator is not a guess. It uses published national dietary reference values for young children and translates them into real menu items. In practice that means:

- An adult fries portion is reduced to a small handful equivalent.
- Nugget counts are capped at a number a small child can realistically finish.
- Sugary drinks are replaced with water or milk by default.
- The app flags when a chosen meal would exceed a reasonable calorie band for the child's age.

Every calculation is shown in plain sentences, so you can see the reasoning instead of trusting a black box. If you disagree with a suggestion, you can override it — the app remembers your choice for the next visit.

---

## 🧂 Allergen and Sauce Notes

Sauce removal is the most requested feature, and for good reason: children's palates are sensitive, and a surprise dollop of mayo can end a meal before it starts. The app lists every sauce in a chosen item and marks each one as removed, kept, or optional. It also surfaces common allergens present in the item so you can make a quick decision at the counter.

This is guidance, not medical advice. Always confirm ingredients with restaurant staff if your child has a serious allergy.

---

## 💡 Everyday Situations This Helps With

- **A tired toddler and a long queue** — the script card means you say everything once, clearly.
- **A picky eater** — you get plain, sauce-free versions of familiar items instead of guessing.
- **Grandparents doing the ordering** — share the card with them and they can handle it.
- **Planning ahead** — save the summary before you leave home and review it in the car.
- **Sharing with other parents** — export the note to Xiaohongshu so friends can copy your setup.

---

## 🛠️ Troubleshooting

**The app will not open.** Make sure the file finished downloading — check that the size looks complete rather than a few kilobytes. Re-download from the release page if unsure.

**Windows shows a warning.** Click **More info** and then **Run anyway**. This appears for any newly published app.

**No stores are found nearby.** Location search needs an internet connection and permission to use your approximate location. Typing a store name manually always works as a fallback.

**The menu looks out of date.** Menus change by region and season. Refresh inside the app, or simply adjust the item manually — the sauce and portion logic still applies.

**The script card language is wrong.** Switch the output language in settings; Chinese and English are both supported.

---

## ❓ Frequently Asked Questions

**Do I need to know anything about MCP or agents?**
No. Those are internal plumbing details. From your side it is a small app you download and open.

**Does it place the order for me?**
No. It prepares your order and your words; you still order at the store or in the official app.

**Is my data uploaded anywhere?**
Your child's age and preferences stay on your own machine. Only menu and store lookups go out to the network.

**Can I use it for two children?**
Yes. Save a profile per child and switch between them before each order.

**Is it free?**
Yes. It is a contest entry shared openly for other parents to use.

---

## 🤝 Feedback and Contributions

Bug reports, menu quirks, and better script phrasing are all welcome. Open an issue on the repository with a short description of what happened and what you expected. Parents' real-world notes are the most valuable input this project gets.

Keywords: agent-skill, amap, claude-code, codex, mcdonalds, mcp, openclaw, parenting, workbuddy, xiaohongshu