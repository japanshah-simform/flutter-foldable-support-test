# flutter-foldable-support

### Your Flutter app, ready for iPhone Duo and foldables, in one conversation with Claude.

It finds every screen that breaks when the phone folds, designs the fix, builds it after you approve,
and **proves your app on regular iPhones didn't change by a single pixel**.

---

## ⌨️ Command

```
/flutter-foldable-support
```

That's the only command you need. Claude takes it from there.

To set it up, once:
1. In your app's root folder, run:
   ```bash
   npx github:japanshah-simform/flutter-foldable-support-test
   ```
   It copies the skill into `.claude/skills/flutter-foldable-support/` and offers to install the
   Python packages it uses (about 150 MB). Run it again to update; add `uninstall` to remove it.
2. Open Claude Code in your app's folder and run `/flutter-foldable-support`.

---

## 🧭 Journey

| | Stage | What you do | What you get |
|---|---|---|---|
| 1 | **Capture** | Answer a few questions, pick what to check | Every screen as it looks today in each pose, with every problem on the screen and in the code |
| 2 | **Design** | Review and approve | A fixed design for every screen |
| 3 | **Implementation** | Say "go ahead", approve the plan, decide to ship | Your module rebuilt to the design, with before/after proof that regular iPhones are unchanged |

Design and Implementation repeat for each module, so you can ship one module at a time. Stop
anytime: `/flutter-foldable-support` continues where it left off.

Capture works in one of two ways, and you choose at the start:
- **Capture real screens (screenshots):** Claude runs your app on the iPhone Duo simulator, uses it
  like a person, and takes screenshots in every pose. Real pixels and real data; needs Xcode.
- **Design the screen components from code:** Claude draws every screen from its Dart code, with
  made-up data. Quicker, and no simulator needed.

---

## 📸 Screenshot

| ❌ Today: the phone layout spills across the fold | ✅ With flutter-foldable-support: designed for the fold |
|---|---|
| <img src="docs/images/before.png" alt="Jobs screen today on a half-open iPhone Duo, with its problems listed"> | <img src="docs/images/after.png" alt="Jobs screen redesigned for the half-open iPhone Duo"> |

You review everything on one page in your browser, with a card per screen. It shows each pose, what
changes and why, and the questions only you can answer. You switch between **Proposed** and
**Current**, mark each screen **Looks good** or **Needs changes**, and export your feedback to Claude.

![The design for a map screen in all four iPhone Duo poses](docs/images/map-design.png)

<sub>Folded, half-open, unfolded and laptop: the map fills the space and the job list moves to its own
side, so nothing important sits in the fold.</sub>

To see a finished review page for a sample app before you start:

```bash
python3 .claude/skills/flutter-foldable-support/scripts/design.py demo --out /tmp/duo-demo && open /tmp/duo-demo/index.html
```

---

## 💬 First chat

> **You:** /flutter-foldable-support
>
> **Claude:** How should I see how your screens look today?
> **Screenshots**: I run your app on the iPhone Duo simulator and use it like a person.
> **Drawn from the code**: quicker, with no simulator needed.
>
> **You:** Drawn from the code
>
> *(Claude confirms where your files live and offers to fix any build settings that block foldables.)*
>
> **Claude:** Found 9 modules and 42 screens. Which should I check first: the whole app, some
> modules, or some screens?
>
> **You:** Just the jobs module
>
> **Claude:** Checked 6 screens: 2 critical, 5 high, 3 medium issues. One change in
> `AppListTile` fixes 4 of them. The report is open in your browser. Next: designs for this module.

Then you review the designs in your browser and reply **"approved"**, and Claude builds them.

### 🔐 If your app has sign-in (screenshots mode)

Claude asks once. You can either:
- **sign in yourself** on the simulator, then tell Claude "done" (also works for Google/Apple, 2FA and OTP); or
- **fill in `.duo/secrets.json`**, e.g. `{ "email": "qa@yourapp.com", "password": "…" }`. Claude never reads the file and its scripts type the values into the app. The file is git-ignored.

---

## 🗣️ Things you can say

| Say | To |
|---|---|
| `capture real screens` / `design screens from code` | Switch how Claude sees your screens (screenshots, or drawn from the Dart code) |
| `/flutter-foldable-support` | Continue with the next step |
| `/flutter-foldable-support check jobs` | Check one module (or `check app`, or one screen like `check /orders`) |
| `/flutter-foldable-support design jobs` | Design a module's screens |
| `/flutter-foldable-support fix jobs` | Fix a module, after you approve its designs |
| `/flutter-foldable-support status` | See progress for every module, and what's next |
| `approved` | Approve the designs you reviewed |

---

## 📋 What you need

| | Drawn from the code | Screenshots from the simulator |
|---|---|---|
| A Flutter app + Claude Code | ✅ | ✅ |
| Python packages (setup step 2 under Command) | ✅ | ✅ |
| Mac with Xcode 27.1 and the iPhone Duo simulator | | ✅ |
| `brew install skarol/tap/duoctl` | | ✅ |
| A way past sign-in (if your app has one): you sign in yourself, or a test account in a file | | ✅ |

Not sure? Start with **drawn from the code**; you can switch any time.

---

## ❓ FAQs

**Will it change my app on regular iPhones?** No. Every change runs only on a foldable, and a
before/after pixel check on a regular iPhone proves it.

**Do I need an iPhone Duo?** No. It uses the Xcode simulator, or no simulator at all in "drawn from
the code" mode.

**How does Claude get past my app's sign-in?** Claude asks you once. You pick one of two ways:
- **Sign in yourself:** sign in on the simulator, then tell Claude "done". This also works for
  Google/Apple sign-in, 2FA and OTP. If the session expires, Claude asks you again.
- **Use `.duo/secrets.json`:** add your test account, e.g.
  `{ "email": "qa@yourapp.com", "password": "…" }`. Claude never reads the file and its scripts type
  the values into the app. The file is git-ignored.

**Will Claude touch real data?** Only the test account you sign in with. It never deletes, edits,
pays or sends anything.

**Can I do one part of the app?** Yes. Check, design and fix one module or even one screen at a time.

---

📖 **Stuck, or want the details?** The **[full guide](docs/GUIDE.md)** has setup checks,
every question Claude asks, troubleshooting and known issues.
