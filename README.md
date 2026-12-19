# LifeSim

A BitLife-style life simulator, built one version at a time to learn C#. It runs in the browser, so it works on a computer **and** a phone.

| Project | What's in it |
|---|---|
| `src/LifeSim.Core` | The game: people, years, events. Plain C#, no screen code. |
| `src/LifeSim.Web` | The screen: Blazor pages that show the game and call its methods. |
| `docs/` | One assignment per version. **Start with `docs/v0.1-assignment.md`.** |

## Set up Visual Studio (once)

1. **Install or update Visual Studio** (Community is free) to the latest version, so it supports .NET 10. In the **Visual Studio Installer**, make sure the **ASP.NET and web development** workload is ticked. That's the part that builds Blazor.
2. **Clone this repo.** On Visual Studio's start window, choose **Clone a repository**, paste this repo's URL (the green **Code** button on GitHub → HTTPS), pick a folder, and click **Clone**. If it asks you to sign in to GitHub, do it. That's what lets you push later.
3. **Open the solution.** If it didn't open by itself: File → Open → Project/Solution → `LifeSim.slnx`.
4. **Set the startup project.** In **Solution Explorer**, right-click **LifeSim.Web** → **Set as Startup Project** (it turns bold).
5. **Run it.** Press **F5** (or the green ▶ button). Visual Studio builds the app and opens it in your browser: a dark phone-shaped screen titled **LifeSim** that says *"Your life hasn't started yet."* That's the blank starting point.

Stop it with **Shift+F5** or the red ■ button.

**Hot reload:** while it's running, edit `Home.razor`, save, and the browser updates. That's handy for layout tweaks.

## Saving your work to GitHub

Visual Studio has Git built in: **View → Git Changes**.
1. Write a short message saying what you did (e.g. `Person class with age and health`).
2. Click **Commit All**.
3. Click the **↑ Push** arrow at the top of that window.

Commit every time something small works. Small commits are a habit worth building now.

## Troubleshooting

- **"The current .NET SDK does not support targeting .NET 10"**: update Visual Studio, or install the .NET 10 SDK from dot.net.
- **The browser opens to a blank or error page**: make sure **LifeSim.Web** (not LifeSim.Core) is the startup project.
- **The page loads but your change doesn't show**: stop (Shift+F5) and run again (F5).
