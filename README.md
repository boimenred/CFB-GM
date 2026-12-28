# 🏈 College Football GM

Run a college football program. Recruit high school players, work the transfer portal, spend your NIL money, build your schedule, and chase a national title. It's a college version of [Football GM](https://football-gm.com/) that runs in your browser.

**[See the features](FEATURES.md)** · **[How to use it](HOW-TO-USE.md)**

![A live game with the TV broadcast on](images/tv-broadcast.png)

## What's in it

- **138 FBS schools**, plus 127 FCS schools if you turn them on
- **Recruiting, NIL, redshirts and the transfer portal**
- **A TV broadcast for every game**, with a made-up crew for each of 17 networks, or the regular play-by-play
- **Bowls and the playoff**, with 4 to 24 teams
- **Weekly rankings, a pregame show, news and the Heisman race**
- **Advanced stats** like air yards, pressures and EPA
- **NFL draft classes** you can download and load into Football GM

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

## Your saves

Leagues save automatically in your browser, on your computer. Back one up with **Tools > Export League** before you clear your browser's data.

## License

This is a modified version of Football GM by ZenGM, LLC, shared under the terms in [LICENSE.md](LICENSE.md). You can share the source code, but please don't host the game or share a built copy. Each person has to build a private copy for themselves.

Not affiliated with ZenGM, the NCAA, the NFL, or any school or network.
