# How to use College Football GM

Want to see what's in it first? Look at the **[features](FEATURES.md)**.

**On this page:** [Install it](#install-it) · [Start a league](#start-a-league) · [Find your way around](#find-your-way-around) · [Play a season](#play-a-season) · [Recruit a player](#recruit-a-player) · [Watch a game](#watch-a-game) · [Use a roster file](#use-a-roster-file) · [Send players to Football GM](#send-players-to-football-gm) · [Save and update](#save-and-update) · [Fix a problem](#fix-a-problem)

## Install it

Method 1: 

You need [Node.js](https://nodejs.org/) 20 or newer.

1. Click **Code**, then **Download ZIP**, and unzip it.
2. Open a terminal in the unzipped folder.
3. Run these one at a time:

```
npm install
npm run build
npm start
```

4. Open <http://localhost:3000>.

Keep the terminal open while you play. Next time, you only need `npm start`.

Stuck? The [how-to page](HOW-TO-USE.md) has more detailed steps and fixes for common problems.

Method 2: 

1. Download this: https://github.com/boimenred/CFB-GM/blob/main/College%20Football%20GM%20(Cloudflare).zip
2. Go to cloudflare, create an account
3. Drag the .zip file into the box on the "account home" page and press deploy when that all loads
4. Give it a minute or two and open your site and you should be good to go
5. For real players, choose New League > Customize > Enter league file URL, and paste: https://raw.githubusercontent.com/boimenred/FBGM/main/CFBGM_real_rosters_2026_with_pictures.json

> **Please don't host it or share a built copy.** The [license](LICENSE.md) lets you share the source code, but each person has to build a private copy for themselves.

## Start a league

1. Click **New League**.
2. Pick your school and a difficulty.
3. Turn on **Include FCS schools** if you want them. It makes the simulation take about twice as long.
4. Click **Create league**.

![The New League page](images/new-league.png)

Players are made up unless you [use a roster file](#use-a-roster-file).

**Don't want to do everything yourself?** Go to **Team > Simple Mode**. "Keep it simple" hands the work to your staff so you can just play the games. "Full experience" puts you in charge. You can also flip each switch on its own.

## Find your way around

![The dashboard](images/dashboard.png)

- **Play**, the green button at the top, moves time forward.
- **League** has standings, rankings, bowls, the weekly schedule and media.
- **Team** has your roster, depth chart, coaches, schedule and finances.
- **Players** has recruiting, the transfer portal, retention and the NFL draft.
- **Stats** has player and team stats.
- **Tools** has league settings, exports and editing.

**What the ratings mean:** 50 is a solid starter, 60 is all-conference, and 70 or higher is one of the best players in the country.

## Play a season

| When | What to do | Then click in the Play menu |
| --- | --- | --- |
| Preseason | Change your schedule in **Team > Build Your Schedule**. Set your game plan on the roster page. | Until regular season |
| Regular season | Recruit, check your depth chart, and watch or sim your games. | One week |
| Bowl season | Play your bowl or playoff games. | One week, or Through bowls and playoff |
| After the playoff | Go to **Players > NFL Draft** and try to keep anybody leaving early. | Until signing day |
| Signing day | See your new class in **League > Recruiting Classes**. | Until player retention |
| Player retention | Make NIL offers to the players you want back in **Players > Player Retention**. Save some money for the portal. | Open the transfer portal |
| Transfer portal | Make offers, then play a day at a time to see who says yes. | One day, or Until preseason |

## Recruit a player

1. Go to **Players > Recruiting**. "Biggest needs" shows the positions you're short on.
2. Click **Recruit** next to a player to see what he cares about, what he wants to be paid and who else he likes.
3. Click **Offer a scholarship**.
4. Choose your pitch. His favorite is marked, and it works best.
5. Bring him in for an official visit. You get a few each week.
6. Check back every week. Raise your NIL offer if another school is pulling ahead.

The more recruits you chase, the less time each one gets, so go after the ones you really want. With **Auto recruit** on, your staff fills out the rest of the class.

![Making an offer](images/recruit-offer.png)

## Watch a game

1. Go to **League > Weekly Schedule** and click **Watch game**.
2. Pick **TV broadcast** or **Play by play** on the right. You can switch at any time.
3. Use the buttons to pause, show one play or skip ahead. The slider sets the speed.
4. In the TV broadcast, click an older play to read what the crew said about it.

![Watching a game](images/tv-broadcast.png)

Click **Sim game** if you only want the result.

## Use a roster file

A roster file, like `CFBGM_real_rosters_2026.json`, fills your league with the players in it.

1. Click **New League**.
2. Under **Customize**, choose **Upload league file**, or **Enter league file URL** to use a link.
3. Choose the file or paste the link. For a file on GitHub, open it, click **Raw**, and copy that page's address.
4. Pick your team and create the league.

Schools that aren't in the file get made-up players.

**For player pictures and school logos,** open `Add pictures and logos.html` in your browser if you have it, choose your roster file, and use the new file it gives you. You can also set a school's logo in **Tools > Manage Teams**.

## Send players to Football GM

1. After the bowls and playoff, go to **Players > NFL Draft**. To see where everybody was picked, click **Until signing day** in the Play menu first.
2. Set the draft year your Football GM league is on, and click **Download draft class**.
3. In Football GM, go to **Players > Draft Scouting**.
4. Click **Import** above that class and pick the file.

![The NFL Draft page](images/nfl-draft.png)

## Save and update

**Saving** is automatic. Leagues are kept in your browser on this computer, so clearing your browser's site data deletes them. To back one up, go to **Tools > Export League**. To bring it back, start a new league and upload that file.

**To update:**

1. Export any league you'd hate to lose.
2. Close your game tabs, then stop the game by pressing Ctrl+C in the terminal.
3. Download the new version and follow the [install steps](#install-it) again.

Your leagues will still be there, as long as you use the same browser and the same address.

## Fix a problem

| Problem | Try this |
| --- | --- |
| `npm` isn't recognized | Install [Node.js](https://nodejs.org/), then close the terminal and open a new one. |
| `npm` can't find `package.json` | The terminal is in the wrong folder. Open it in the one that has `package.json`. |
| The page won't load | Make sure the terminal is still open and running `npm start`. |
| Your leagues are missing | Use the same browser and the same address, <http://localhost:3000>. |
| It still shows the old version | Close every game tab and reload with Ctrl+Shift+R, or Cmd+Shift+R on a Mac. The version number is at the bottom of each page. |
| Simulating is slow | Turn off FCS in **Tools > League Settings**, under College. It changes the next season. |

---

Built on Football GM by ZenGM, LLC. Not affiliated with ZenGM, the NCAA, the NFL, or any school or network.
