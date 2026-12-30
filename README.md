# Awesome Programming Games

## An ultra mega giga curated list of programming games

N.b.: Only *readily playable* games will be included here. This means that
original code is available (as well as a separate emulator if needed), or one
or more reimplementations, or both. Examples such as
[*Struggle*](https://corewar.co.uk/struggle.htm) are
all well and good but are excluded by this criterion. Additionally there have
to be at least some scraps of documentation. This would appear to exclude a
game like [*'bot*](https://corewar.co.uk/bot.htm). Lastly, I have now specified
as a [response to a question on a pull
request](https://github.com/readyready15728/awesome-programming-games/pull/18),
namely "What qualifies a game as being gamified?" that "The application or
site should have many of the trappings of a traditional computer or video
game." Currently, a number of entries included in the `README.md` do not fit
this criterion and will eventually be moved to a separate `README.md`. The
two destination repositories I have in mind will be `awesome-coding-challenges` for
general coding challenges and `awesome-ctf-challenges` for
cybersecurity-specific coding challenges.

In addition, I will not be accepting any submissions directly related to large
language models, also known as LLMs. AI up to and including deep learning
models geared towards specific purposes such as speech recognition and
computer vision is great and will continue to be highly valuable in the
future. LLMs on the other hand are extremely bloated, failed attempts at
artificial *general* intelligence—crappy replacement humans with many, many
negative effects on society. I now use all of them as little as possible and
do not support them. I hope the bubble bursts soon.

## Classic Games (in Order of Release)

| Title | Description and Notes |
|-------|-----------------------|
| [*Darwin* (1961)](https://corewar.co.uk/darwin.htm) | A historically significant game and experiment in artificial life first implemented on an IBM 7090 at Bell Labs. Players create machine code "organisms" with the twofold goals of becoming the most prolific replicators and wiping out all of their foes. |
| [*RobotWar* (1970s)](https://corewar.co.uk/robotwar.htm) | A programming game originally written for the legendary PLATO system. (For more information on PLATO, consider picking up [*The Friendly Orange Glow*](http://friendlyorangeglow.com/) by Brian Dear.) The original object of the game was to use a register-based language apparently inspired by assembly and BASIC to control the movement, radar and gun of a battle robot and be the last standing out of two. A later Apple II release available on the linked website expanded the number of contestants to as many as five. There is even a [Clojure reimplementation](https://github.com/richardharrington/robotwar), though it seems incomplete. |
| [*Color Robot Battle* (1981)](https://corewar.co.uk/colorrobotbattle.htm) | A game with a similar premise as *RobotWar*, though competing robots are now armed with missiles as well as a laser gun. In addition, the language created for this game appears to be partially inspired by Logo. The retrocomputing site [Color Computer Archive](https://colorcomputerarchive.com/) hosts the [original TRS-80 binary](https://colorcomputerarchive.com/repo/Disks/Games/Color%20Robot%20Battle%20(Tandy).zip) as well as a [PDF of the original manual](https://colorcomputerarchive.com/repo/Documents/Manuals/Games/Color%20Robot%20Battle%20(Tandy).pdf). |
| [*Rocky's Boots* (1982)](https://www.myabandonware.com/game/rocky-s-boots-cp) | An educational logic puzzle game that teaches the fundamentals of digital logic circuits for ages 9 and up, which received wide acclaim. The Color Computer Archive has the [manual](https://colorcomputerarchive.com/repo/Documents/Manuals/Educational/Rocky's%20Boots%20(The%20Learning%20Company).pdf) corresponding to the Commodore 64 and DOS binaries found on My Abandonware. (Author's link no longer works properly.) |
| [*Robot* (1983)](https://corewar.co.uk/robot.htm) | Another *RobotWar* derivative with a language inspired by assembly and BASIC written for the somewhat obscure early home computer known as the [Sol-20](https://www.sol20.org/). *Robot* innovates on the existing formula with the addition of shields and cloaking devices to protect the fighting robots and the addition of land mines, electric fences and blockades on the battleground. The title link has binaries written in a text format with the extension of `.ent`, which are to be used with the emulator, called [Solace](https://www.sol20.org/solace.html). |
| [*Core War* (1984)](https://corewar.co.uk/) | Another game in the vein of *Darwin*, which is a bit more refined as I understand it. The website hosts a number of resources on Core War, including executables and documentation, along with a [1998 Usenet post from `rec.games.corewar`](https://corewar.co.uk/darwin/kline73.txt) that draws more concrete comparisons between the two aforementioned games than what I can provide here. |
| [*DROID* (1984)](https://corewar.co.uk/droid.htm) | A rather obscure one for an obscure family of computers, the [HP-3000 series](https://en.wikipedia.org/wiki/HP_3000). The game itself is written in [Systems Programming Language](https://en.wikipedia.org/wiki/Systems_Programming_Language), while the robots are programmed with a stack-based language called "D-code". |
| [*Robot Odyssey* (1984)](https://en.wikipedia.org/wiki/Robot_Odyssey) | The sequel to *Rocky's Boots* and even more challenging! |
| [*ChipWits* (1984-1985)](https://en.wikipedia.org/wiki/ChipWits) | A programming game originally released on Macintosh (1984), and later ported to Commodore 64 and Apple II (1985), written by Doug Sharp and Mike Johnston. The player uses a visual programming language called IBOL to teach a virtual robot how to navigate various environments of varying difficulty. The game straddles the line between entertainment and programming education. The original versions are easily [playable via in-browser emulation](https://chipwits.com/retro/) on the game's [official website](https://chipwits.com/). The [FORTH source code](https://github.com/chipwits/chipwits-forth) for the game was [recovered](https://chipwits.com/2024/11/16/chipwits-40th-birthday-original-forth-code-open-sourced/) and released for the game's 40th anniversary. The game has a modern reboot on Steam. (See below.) |
| [*Arena* (1985)](https://corewar.co.uk/arena.htm) | Another one where robots duke it out on a shared battleground. The language appears to be a fairly pure assembly language without too many other influences. |
| [*Crobots* (1985)](https://corewar.co.uk/crobots.htm) | The "C" is pronounced like in "C programming language", because this variant of the battling robot formula uses a subset of C as opposed to an assembly variant. In addition to the title link there is also a dedicated [*Crobots* website](https://crobots.deepthought.it/home.php). It includes a somewhat buried [HTML-formatted manual](https://crobots.deepthought.it/html/manual.html). |
| [*P-Robots* (1988)](https://corewar.co.uk/probots.htm) | Inspired by *Crobots* but players use Pascal to program contestants. Includes various embellishments on the basic formula, including the option of teams instead of a battle royale. |
| [*Omega* (1989)](https://corewar.co.uk/omega/) | Automated tank battler with a campaign that requires the player to overcome increasingly difficult challenges (while being allowed increased budgets at each stage) until they unlock the titular "omega" unlimited budget for tank design. As in several previous titles, team tactics are possible. The tank language was subject to intense quality testing during development and is a BASIC variant, easing the difficult task of programming the tanks. The website includes dozens of tank designs. |
| [*Jintori* (1990)](https://corewar.co.uk/jintori.htm) | "*Jintori* is played on a 180×180 grid by programs written in an assembly-like programming language. The aim of the game is to surround as much territory as possible." It appears to be loosely inspired by the game of [Go](https://en.wikipedia.org/wiki/Go_(game)) but I can't tell you more because the documentation is in Japanese. |
| [*Battle Droids* (1991)](https://corewar.co.uk/battledroids.htm) | Another, perhaps lesser-known tank battler using BASIC. The documentation seems quite excellent. |
| [*ARobots* (1992)](https://corewar.co.uk/arobots.htm) | Tank battle royale using 8086 assembly. Documentation is fairly scant but several pre-built robots are available. The available primitives include a random number generator, reminding me of how science fiction author Fred Saberhagen's fictional killing machines known as "[Berserkers](https://tvtropes.org/pmwiki/pmwiki.php/Literature/Berserker)" use random numbers based on radioactive decay to make their behavior unpredictable. |
| [*AT-Robots* (1992)](http://necrobones.com/atrobots/) | Tank battler using assembly-like language with a few interesting nuances in addition to the standard milieu, such as the need to manage heat. Website includes the results of past tournaments and the source code of robot tanks entered into said tournaments. |
| [*Combat Zone* (1993)](https://corewar.co.uk/combatzone.htm) | Shareware robot battler for Windows 3.x. Language possibly inspired by Logo. |
| [*CoreLife* (1993)](https://corewar.co.uk/corelife.htm) | "Programs are written in a two-dimensional assembly-like language. Each instruction has one or two arguments and direction flags to indicate the flow of control." An influence on the later *TIS-100*? |
| [*TclRobots* (1994)](https://wiki.tcl-lang.org/page/TclRobots) | Like *Crobots* but with Tcl instead of C. Both written by the same author, Tom Poindexter. |
| [*MindRover* (1999)](https://en.wikipedia.org/wiki/MindRover) | The spiritual successor to *Robot Odyssey*, with robots powered by circuit building somewhat like a visual hardware description language. These robots can then be set loose on a number of different challenges and not only warfare as in many other titles. |
| [*TORCS* (2001)](http://torcs.sourceforge.net/) | *The Open Racing Car Simulator*, developed since 1997 and usable both with human driving and the automated sense relevant here. Has been used in [numerous research papers](https://scholar.google.com/scholar?q="Open+Racing+Car+Simulator") since its release. |

## Recent Games, Traditional Software

### Tomorrow Corporation (in Order of Release)

| Title | Description and Notes |
|-------|-----------------------|
| [*Human Resource Machine*](https://tomorrowcorporation.com/humanresourcemachine) | Rather than being a tank battler, this newer title expects you to use a toy assembly language to match inputs to expected outputs in a cute corporate office environment. Having played this game myself, I liked the idea but the lack of labeled subroutines and resulting visual spaghetti code really started getting to me after level 20. |
| [*7 Billion Humans*](https://tomorrowcorporation.com/7billionhumans) | The sequel to *Human Resource Machine*, but with parallel computing! Haven't played this one yet. |

### Zachtronics (in Order of Release)

(N.b.: I am not including *all* Zachtronics games but only those that fall
under the "programming" rubric. I have now excluded a number of titles such as
*SpaceChem*.)

| Title | Description and Notes |
|-------|-----------------------|
| [*KOHCTPYKTOP: Engineer of the People*](http://www.zachtronics.com/kohctpyktop-engineer-of-the-people/) | The title appears to be Cyrillic but those are really just capitalized ASCII characters that match their Cyrillic counterparts. Presumably pronounced "CONSTRUCTOR". The game is based on designing integrated circuits based on specifications provided by a manager in what is presumably some sort of Soviet factory, with an overarching plot somehow involving a mysterious connection to communism. |
| [*TIS-100*](http://www.zachtronics.com/tis-100/) | 80's-themed assembly language puzzle with multiple independently programmable nodes capable of communication with each other, apparently a sort of [MIMD architecture](https://en.wikipedia.org/wiki/Multiple_instruction,_multiple_data). Features extensive manual that reads "like the real thing". |
| [*SHENZHEN I/O*](http://www.zachtronics.com/shenzhen-io/) | Build increasingly complex digital logic circuitry, this time not for your Soviet boss, but as a worker for a private firm in the "electronics capital of the world". Shares the same sort of extensive, realistic documentation present in *TIS-100* and includes a solitaire minigame. |
| [*EXAPUNKS*](http://www.zachtronics.com/exapunks/) | Multi-agent programming in assembly with a strong cyberpunk flair. [Users have likened the overall architecture to multi-threading or even the more advanced model put forward by Erlang.](https://www.reddit.com/r/exapunks/comments/hxwyzv/whats_the_analog_to_exas_in_realworld_programming/) |

### Others

| Title | Description and Notes |
|-------|-----------------------|
| [*1-DC*](https://89o.itch.io/1dc) | Find out what happened to your spouse by solving algorithmic puzzles using what looks like an extremely stripped-down [APL](https://en.wikipedia.org/wiki/APL_(programming_language)) using only three commands. |
| [*1000-BIT*](https://89o.itch.io/1000-bit) | Use a custom C-like programming language to implement various math functions, but there's a catch: (almost) everything is in binary. |
| [*The 6-digit computer*](https://89o.itch.io/6dc) | Solve various algorithmic puzzles with what the author calls a "bijective senary" number system, having only the digits 1-6 (no 0 even). Author advises that the quality of the game is very low. |
| [*A=B*](https://thinkygames.com/games/a-equals-b/) | "A programming puzzle game with only one instruction: `A=B`, which means replacing `A` with `B`." Unlike most minimalist approaches this one deals with string handling rather than any sort of assembly variant. |
| [*Adventure Land*](https://adventure.land/) | Indie MMORPG with optional automation of tedious grinding by programming player characters with JavaScript. (Appears to be abandoned.) |
| [*AI Learns to Drive*](https://store.steampowered.com/app/3312030/AI_Learns_To_Drive/) | Kind of self-explanatory, but the game concerns [creating and training neural networks with evolutionary computing](https://en.wikipedia.org/wiki/Neuroevolution) in order to make a car that cannot merely drive but beat all other opponents on the racing track. |
| [*Alan's Automaton Workshop*](https://store.steampowered.com/app/1289990/Alans_Automaton_Workshop/) | Game where you build steampunk automata to solve various problems for clients. Despite what the name suggests, the automata appear to be of the [finite state](https://en.wikipedia.org/wiki/Finite-state_machine) variety rather than Turing machines. |
| [*Algo Bot*](https://store.steampowered.com/app/286300/Algo_Bot/) | Rescue a colony ship's mission in space using a visual programming language. Users have claimed to experienced various difficulties including with a buggy Linux native version. |
| [*Algorithms*](https://store.steampowered.com/app/5042050/Algorithms/) | Practice data structures and algorithms offline in C, run test suites and get scored on instruction counts in a RISC-like assembly language. |
| [*AntMe!*](http://www.antme.net/) | Learn to program by automating computerized cartoon ants in C# or VB.NET! Much documentation appears to be only available in the original German. |
| [*Arcane Assembly*](https://arcane.ionforgelabs.com/) | Fast-paced fantasy metroidvania where you (a mage) create increasingly powerful and sophisticated spells using a visual programming language. |
| [*Automachef*](https://www.rhombicogames.com/game/automachef/) | Meet the demands of a hectic commercial kitchen the best way anyone can: with programming! There are two related assembly languages used in game with some helpful visual elements for neophytes. |
| [*Autonauts*](https://denki.co.uk/games/autonauts/) | Build and, of course, automate a colony of agriculture and industry using a Scratch-like visual programming language. |
| [*Bashcrawl*](https://gitlab.com/slackermedia/bashcrawl) | "Learn Linux commands by playing a simple text adventure." |
| [*Battlesnake*](https://play.battlesnake.com) | Multi-player "Snake" game with the standard goal of becoming a bigger snake by eating but also of avoiding other snake bots. Game is entirely language-, platform- and algorithm-agnostic and demands only that you implement a web server that implements the game's API, which is used to map the state of the board to the next move at any given time step. |
| [*The Bibites: Digital Life*](https://www.thebibites.com/) | Another neuroevolution game like the aforementioned *AI Learns to Drive* except with an [artificial life](https://en.wikipedia.org/wiki/Artificial_life) theme rather than one about racing. |
| [*Blackdoor*](https://store.steampowered.com/app/4562430/Blackdoor/) | "You're a hacker with a terminal and four terrible scripts - time to rewrite them." Write time-sensitive hacking scripts in what appears to be something like Python with a few JavaScript features in order to get your paydata before the trace completes. |
| [*Botomy*](https://botomy.com/) | RPG-style game with free-for-all and cooperative survival modes, also driven by a technology-agnostic API approach. |
| [*Brainfuck Challenge*](https://store.steampowered.com/app/3708560/Brainfuck_Challenge/) | Learn and solve puzzles in the esoteric programming language [Brainfuck](https://esolangs.org/wiki/Brainfuck). Enough said. God have mercy on you. |
| [*Bug Brain*](http://www.biologic.com.au/bugbrain/) | Automate a digital ladybug and perform other experiments by building neural networks. Since exclusive OR (XOR) is one of the examples it appears safe to assume these aren't only perceptrons depicted on the website. |
| [*ChipWits*](https://store.steampowered.com/app/2330720/ChipWits/) | A modern reboot of the original 1984 version, ChipWits combines a 60+ mission factory automation campaign that doubles as a tutorial, 8 classic missions from the original, and periodic "ChipWit Challenge" puzzles with a global leaderboard. You program your robot using IBOL, a visual programming language, which makes it accessible to non-programmers as well. |
| [*Clank-Robotics*](https://store.steampowered.com/app/4443390/ClankRobotics/) | Another entry into the arena robot battler genre, 3-D and with visual programming language. |
| [*Code E.D.*](https://jaywee1115.itch.io/code-ed) | Use Lua to program a robot exploring a new habitable planet for humankind. Features a fairly sophisticated editor with help features and interactive debugger. |
| [*Code Tycoon*](https://store.steampowered.com/app/4347780/Code_Tycoon/) | Begin a startup in 1980 and expand your company over 40+ years, from just you in your garage to a corporation with 100 employees. Along the way you'll deliver code in 20 languages "from BASIC and COBOL to Python, JavaScript and Rust". |
| [*Code: Terraform*](https://store.steampowered.com/app/868160/Code_Terraform) | A terraforming game set on a frozen alien planet where every machine, vehicle, drone, and atmospheric system is controlled by Python-style scripts. Industrial automation chains (mining → smelter → fabricator → shipping), atmospheric simulation, and a story-driven mystery uncovered through transmissions. Custom tree-walking interpreter. Free Steam demo available. |
| [*Codemancer*](https://codemancergame.com/) | Learn to program using a specialized visual programming language. Targeted at ages 6-12, but suitable for all ages. |
| [*Colobot*](https://colobot.info/) | Use a bespoke language similar to C++ and Java to explore and colonize hostile planets after life on Earth is threatened by a great cataclysm. |
| [*Comet 64*](https://store.steampowered.com/app/1397290/Comet_64/) | Use a hybrid of assembly and C-like syntax to unlock the mysteries of the titular fictional computer. Includes leaderboards for minimizing instruction and cycle counts. |
| [*Compile & Defend*](https://store.steampowered.com/app/4915240/Compile__Defend/) | A tower defense game where you don't control the towers manually but instead code them to respond on each tick in Python, JavaScript, C++, C#, Rust, Zig or Lua. "Better algorithms defeat more towers." |
| [*Craftomation: Programming & Craft*](https://luden.io/craftomation/) | Automate the terraforming of a frozen planet with robots programmed using a visual programming language. |
| [*Crescent Loom*](https://crescentloom.com/) | Evolve digital creatures using biologically plausible neural nets. |
| [*CRUMB Circuit Simulator*](https://www.crumbsim.com/) | 3-D sandbox circuit simulator without the hassle of component failure or ordering parts. Includes microcontroller emulation programmable with Arduino code. |
| [*Cyber Sentinel*](https://store.steampowered.com/app/485970/Cyber_Sentinel/) | Experience the hacker's side of cyberpunk by using visual programming to create computer viruses. |
| [*Database Detective: Minor Crimes Division*](https://thinkygames.com/games/database-detective-minor-crimes-division) | Help the city of Los Zorangeles by solving criminal cases with the power of SQL queries. |
| [*DeepestWorld*](https://deepestworld.com/) | Explore, hunt monsters, gather resources, craft and grind using JavaScript to automate the actions of your character. |
| [*Debugger 3.16: Hack 'n' Run*](https://store.steampowered.com/app/339720/Debugger_316_HacknRun/) | Help a sentient debugger get rid of all the bugs in a developer's game worlds. |
| [*Duskers*](http://duskers.misfits-attic.com/) | "Pilot drones into derelict spaceships to find the means to survive and piece together how the universe became a giant graveyard Pilot drones into derelict spaceships to find the means to survive and piece together how the universe became a giant graveyard." |
| [*Desynced*](https://www.desyncedgame.com/) | Futuristic survival game where said survival depends on programming a swarm of robots using a visual programming language. |
| [*Echoes of the Architects*](https://echoes-of-the-architects.com/) | Use a very high-level programming language to compete in an RTS autobattler. |
| [*Else Heart.Break()*](http://elseheartbreak.com/) | 3-D graphical adventure game in which numerous everyday objects can be programmed as a means of solving the game's puzzles. |
| [*The Farmer Was Replaced*](https://store.steampowered.com/app/2060160/The_Farmer_Was_Replaced/) | "Program and optimize a drone to automate a farm and watch it do the work for you. Collect resources to unlock better technology and become the most efficient farmer in the world. Improve your problem solving and coding skills." |
| [*git gud*](https://store.steampowered.com/app/1490570/git_gud/) | A command line puzzle game where you git gud at Git by typing in the correct Git commands. |
| [*git-gud*](https://github.com/benthayer/git-gud) | An open source game like the other one with almost the same name. These appear to be completely unrelated efforts where the authors used the same lame pun. |
| [*git-game*](https://github.com/git-game/git-game) | "Terminal game to test Git skills." |
| [*git-game-v2*](https://github.com/git-game/git-game-v2) | Sequel to git-game testing the user on more advanced aspects of Git. |
| [*Gladiabots*](https://gladiabots.com/) | Configure squads of robots with a visual programming language. Test and improve your strategies then deploy them on the battlefield against against computer opponents or online against other humans. |
| [*Glitchspace*](https://spacebudgie.itch.io/glitchspace) | Use a physics- and geometry-based visual programming language to reprogram the game itself and solve puzzles to find your way home from a cyberspace world. |
| [*GNU Robots*](https://www.gnu.org/software/gnurobots/) | Program a little robot in Scheme (specifically GNU Guile) to navigate a maze, finding food for energy, prizes to increase your score, and evading or neutralizing "baddies". |
| [*Graphomata*](https://graphomata.com/) | Use a visual programming language to create [graphs](https://www.britannica.com/topic/graph-theory) (as in "mathematical networks") matching desired specifications and see your solutions come to life both as graphs and as a number of other programming languages. |
| [*Grey Hack*](https://greyhackgame.com/) | MMO hacking simulation with vast procedurally generated network of potential target computers. |
| [*Hacker Simulator*](https://store.steampowered.com/app/1754840/Hacker_Simulator/) | Rise to prominence in the hacker world with various underhanded deeds. Game describes itself as "inspired by" real hacking methods rather than a completely faithful simulation. |
| [*Hacker's Journey*](https://store.steampowered.com/app/4730180/Hackers_Journey/) | Hightly realistic story-driven cybersecurity game written by subject matter experts. "No Hollywood hacking." |
| [*hackmud*](https://hackmud.com/) | Another hacking MMO with deliberately campy "retro" hacking aesthetics and strong player-run elements, all powered by the (love it or hate it) universal language of the Internet, JavaScript (ES6, with "strict" mode enabled). |
| [*Hacknet*](https://hacknet-os.com/) | Terminal-driven hacking game with campy Hollywood aesthetics. Pretty fun, but consider a caveat from one of the reviews on Steam: "Solid game, but if you want to do real hacking, go to TryHackMe or HackTheBox." |
| [*Hack 'n' Slash*](https://www.doublefine.com/games/hack-n-slash) | Imagine *The Legend of Zelda* but you can hack the game itself to move towards victory. |
| [*Hard Chip*](https://hardchip.io/) | 3-D digital logic simulation predictably starting with NAND and NOR gates and building up to an 8-bit [ALU](https://en.wikipedia.org/wiki/Arithmetic_logic_unit) ... or more, if you so desire. Propagation delay matters so be sure your designs are efficient! |
| [*HELLO HACKER*](https://store.steampowered.com/app/4119130/HELLO_HACKER/) | Expose a deadly government surveillance program using what look like somewhat realistic Linux commands. Guy Fawkes mask optional. |
| [*HI-216*](https://89o.itch.io/hi-216) | Emulator for a (fictional) old graphing calculator where the goal is to implement mathematical functions using a constrained onboard algebraic language. |
| [*How to Hack In?*](https://store.steampowered.com/app/1199830/How_To_Hack_In/) | Semi-realistic hacking simulator in a real-time, procedurally generated world. Carry out various exploits while leaving behind no trace and profit from both above-board financial and illicit paydata trading. Be aware that the game does little hand-holding. |
| [*I Fetch Rocks*](https://store.steampowered.com/app/1543380/I_Fetch_Rocks/) | Fulfill increasingly demanding contracts as an asteroid hauler and upgrade your ship with logic circuits. |
| [*IT Specialist Simulator*](https://pixelteamred.com/it/) | Simulation of numerous possible experiences in the IT industry including the use of Python, Git and SQL databases. |
| [*Joy of Programming - Software Engineering Simulator*](https://store.steampowered.com/app/2216770/JOY_OF_PROGRAMMING__Software_Engineering_Simulator/) | Use Python for automation and machine learning. The focus appears to be on manufacturing and uncrewed autonomous combat vehicles. Author recommends that you have prior experience with programming and don't go in as a beginner. |
| [*Juno: New Origins*](https://www.simplerockets.com/) | 3D aerospace sandbox with realistic physics where the player can simulate rockets, planes, cars and more and automate them with a visual programming language. |
| [*Kodu*](https://www.kodugamelab.com/) | Create 3-D worlds with agents and objects and control them using a visual programming language. Intended for children but can be used at all ages. |
| [*KnotBot*](https://store.steampowered.com/app/1269830/KnotBot/) | "Solve coding problems with knots and yarn-balls instead of text and numbers." Also has a visual programming language. |
| [*Learn Git Branching*](https://learngitbranching.js.org/) | Interactive Git tutorial from basic commands to increasingly arcane ones. |
| [*Learning Factory*](https://luden.io/lf/) | A Factorio-like game about making cats happy where you can use machine learning to increase quality of service. There is also an [eductional version](https://luden.io/lfedu/). |
| [*Logic World*](https://logicworld.net/) | Think Minecraft, but exclusively for digital logic. Includes multiplayer options. |
| [*LogicBots*](https://store.steampowered.com/app/290020/LogicBots/) | Design and build robots in a 3-D world and combine logic gates to control their behavior and meet various objectives. |
| [*Manufactoria 2022*](https://thinkygames.com/games/manufactoria-2022/) | A game about creating robotic finite automata that pass increasingly difficult tests, a greatly expanded remake of the original Flash game *Manufactoria*. (See below.) |
| [*Marvellous Inc.*](https://marvellous.itch.io/marvellous-inc) | Get hired by a sketchy international conglomerate and uncover its secrets as you write assembly code to solve increasingly complex tasks. |
| [*Mechanica*](https://store.steampowered.com/app/1226990/Mechanica/) | Automate manufacturing and base defenses using a visual programming language in an inhospitable desert wasteland. |
| [*MHRD*](https://thinkygames.com/games/mhrd/) | Work for the startup company "Microhard" and build circuitry with a hardware description language starting from basic logic gates and leading all the way up to a full-fledged CPU.   |
| [*Minecraft Hour of Code*](https://code.org/minecraft) | Learn CS and AI fundamentals (legally and with due process) in Minecraft. |
| [*Mnemonimov*](https://store.steampowered.com/app/3854110/Mnemonimov/) | "Low-level programming sandbox inspired by early game consoles." Despite the retro inspirations, the architecture is 32-bit, putting it at least in the PlayStation era, albeit not in terms of graphics (320x240, monochrome). Comes with a comprehensive development environment but no tutorial and only a reference manual. Not for the inexperienced! |
| [*Move Code Lines*](https://store.steampowered.com/app/1300310/Move_Code_Lines/) | Debug and fix code with the huge caveat that you can only do so by altering the order of existing lines, hence the name. |
| [*NebuLeet*](https://store.steampowered.com/app/3024370/NebuLeet) | Lead a paramilitary force against a nascent dangerous cult, including with programmable ships that, if well-instructed, can even turn the tide against superior technology. |
| [*Neon Noodles*](https://neonnoodles.com/) | Run a hectic commercial kitchen, but with visually programmed robots to lighten the load. |
| [*Net.Attack() - Code or Die!*](https://store.steampowered.com/app/3047370/NetAttack__Code_or_Die/) | Cyberpunk [bullet heaven](https://en.wikipedia.org/wiki/Bullet_hell#Bullet_heaven) hacking game driven by visual programming. |
| [*Oh My Git*](https://ohmygit.org/) | Learn Git with an educational open source game. |
| [*Omega Crafter*](https://store.steampowered.com/app/2262080/Omega_Crafter/) | Gather resources, craft items and fight strong enemies in an open world with your sidekick, Grammi, who responds to instruction using a visual programming language. Eventually you can even have multiple Grammis. |
| [*One Dreamer*](https://www.one-dreamer.com/thegame/) | Help a burnt-out indie game developer rediscover his love of video games with a C#-based programming language. |
| [*Pony Island*](https://www.pony-island.com/) | Escape from an arcade machine devised by the devil himself by modifying its infernal software. |
| [*Pragma Twice*](https://www.bryanpg.com/games/pragma_twice) | A game where your consciousness has been transferred into a new robotic body deep in a research facility that doesn't seem to adhere closely to medical ethics. Unfortunately the kernel of your robotic mind is written in JavaScript and you must augment it to solve increasingly complex levels. Everything in the world has an API and every level can be automated. |
| [*Prelogate*](https://thinkygames.com/games/prelogate/) | Solve puzzles by redirecting, mixing and controlling laser beams with logic gates. |
| [*Prime Mover*](https://www.4bitgames.com/primemover) | Build circuit boards from basic transistors  to whole processors, uncovering the story of "Byte of Burden" along the way. |
| [*Programming Game*](https://sentry456123.itch.io/programming-game) | Somewhat generically named game where the goal is to get your robot to bring crates to the hole. Language resembles a more verbose assembly and makes use of pointers. |
| [*Programming Puzzles*](https://aerokev.itch.io/programming-puzzles) | Also somewhat generically named game where robots carry out a Logo-like programming language to move objects into the right positions. Mercifully, unlike another puzzle mentioned here, it is possible to pull as well as push. |
| [*Pure Logic*](https://store.steampowered.com/app/1861500/Pure_Logic/) | A game which, as the name suggests, is a very minimalist affair focused on making combinational logic circuits all true. |
| [*Quadrilateral Cowboy*](https://blendogames.com/qc/) | Retrofuturist hacker game where you sell your skills to the highest bidder while using your state-of-the-art hacking deck with a 56k modem and 256K of RAM. |
| [*Quantum Odyssey*](https://thinkygames.com/games/quantum-odyssey/) | Build real quantum algorithms like Deutsch-Jozsa and Grover's search with a faithful simulation and gain an understanding of what (might) greatly shape the future of computing. Includes hundreds of puzzles (even without user-generated content) and a highly fast-paced PvP mode. |
| [*QuantumPulse 2A*](https://www.quantumpulse.link/) | Solve programming puzzles in assembly on a fictional computer with radio communications and unique limitations. Includes leaderboards that reward highly optimized solutions where you can compete against friends and the global community. |
| [*Replicube*](https://www.walaber.com/replicube) | Puzzle game about writing code in Lua to replicate 3-D voxel objects. |
| [*Retro Gadgets*](https://www.retrogadgets.game/) | "Invent, build, code, and customize electrifying gadgets to share them with the world." Finished gadgets, like calculators, handheld consoles and so forth are fully programmable with Lua. As suggested by the description supplied by the game studio, gadgets can be shared with the entire community of players. |
| [*RLBot*](https://rlbot.org/) | Framework for writing bots that drive cars in *Rocket League*. Bots can be written in Scratch, Python, and several other languages, then play matches against other bots or humans. The community runs regular bot tournaments. |
| [*Robo Instructus*](https://www.roboinstruct.us/) | Automate a salvage robot using a simple high-level programming language and master said language just as you master your robot. |
| [*Robocode*](https://robocode.sourceforge.io/) | Revisiting the classing robot tank formula of old, with duels, all-against-all battles and two opposing teams. Comes with an original, fully implemented original based on Java and a newer work in progress based on a client/server architecture allowing many languages. |
| [*Robocoder - Dwarf Mountain*](https://store.steampowered.com/app/2212850/Robocoder__Dwarf_Mountain/) | Operate your discovery droid Mar10 and solve logic- and physics-based puzzles in a handcrafted world. Apparently abandoned in early access. |
| [*Robospital*](https://store.steampowered.com/app/2576580/Robospital/) | Run a hospital for robots and cure their ailments with Python. Appears to have pretty basic content and should therefore be suitable for beginners. |
| [*Robot Rumble 2*](https://www.robot-rumble.com/) | 3-D game emulating the violent duels of [*BattleBots*](https://en.wikipedia.org/wiki/BattleBots) except these robots are programmed to be autonomous thanks to you, the player. (The original Robot Rumble appears to have been abandoned.) |
| [*Rogue Bit*](https://roguebit.bigosaur.com/) | Assist a single bit that became sentient in escaping from an 8-bit computer to the outside world. |
| [*Scalatron*](http://scalatron.github.io/) | Compete with other robots in a virtual arena for energy and survival using—you guessed it—Scala. Author alleges that "Scalatron may be the quickest and most entertaining way to become productive in Scala". |
| [*Screeps*](https://screeps.com/) | Technically two separate games of the robot battler genre, *Screeps: Arena*, which has fast-paced 1v1 battle where matches are based on ratings, and *Screeps: World*, a slower-paced persistent MMO world with PvP and PvE features. The primary language for Screeps is JavaScript but transpilation and WASM enable a number of other languages, such as TypeScript and Python. |
| [*Selfless Heroes*](https://selflessheroes.fr/) | Lead your heroes through the dungeon towards victory using high-level parallel programming. |
| [*SIC-1*](https://thinkygames.com/games/sic-1/) | Climb the corporate ladder (and leaderboards) by using an ISA with only *one* instruction. |
| [*The Signal State*](https://signalstate.io/) | Use code and circuitry to repair machines patterned on modular synthesizers and help recover from a post-apocalyptic future. |
| [*Silicon Zeroes*](http://pleasingfungus.com/Silicon%20Zeroes/) | Travel back to the 60s and prevent the very first Silicon Valley startup from imploding by designing novel computing hardware from the ground up. |
| [*Syscall: Ring Zero*](https://chillingmoose.com/syscall/) | Cyberpunk reverse engineering and assembly game set in a private 90s warez BBS. |
| [*SokoCode*](https://werxzy.itch.io/sokocode) | The classic puzzle [*Sokoban*](https://en.wikipedia.org/wiki/Sokoban) but with assembly language. |
| [*Star Stuff*](https://thinkygames.com/games/star-stuff/) | Visual programming game where you instruct bots on how to run a star factory, sometimes pitching in with your own manual labor. |
| [*Stone Story RPG*](https://stonestoryrpg.com/) | ASCII art RPG with strategic combat and deep crafting system that includes automation with its own bespoke scripting language, Stonescript. |
| [*Stormworks: Build and Rescue*](https://store.steampowered.com/app/573090/Stormworks_Build_and_Rescue/) | Design, create and pilot your own air sea rescue service, including the use of Lua scripting for custom behavior. |
| [*Super Markup Man*](https://www.roppychop.com/pc/markup-man/) | Learn HTML and CSS with a 2-D puzzle platformer. |
| [*Swarm*](https://swarm-game.github.io/) | Terminal-based programming and crafting game where you gather resources to start with basic robots then create ever more sophisticated models. |
| [*Swift Playgrounds*](https://apps.apple.com/app/id1496833156) | Apple's official free app for learning Swift on Mas OS devices, requiring no prior experience. |
| [*Terminal ESC*](https://store.steampowered.com/app/2809460/Terminal_ESC/) | Terminal-driven "escape room" with no docs and no tutorial "inspired by a bad day with a package manager". |
| [*ToonTalk*](http://www.toontalk.com/) | Visual programming environment intended for use by children, with constructs based on familiar everyday objects, yet apparently one of the few implementations of [concurrent constraint logic programming](https://en.wikipedia.org/wiki/Concurrent_constraint_logic_programming). Includes a legacy desktop version and a modernized web-based version. (Apparently there is also a Claude port now too which I am going to let slide only because of the historical importance of the game. *Caveat utilitor.*) |
| [*Tower Networking Inc.*](https://store.steampowered.com/app/2939600/Tower_Networking_Inc/) | ISP simulation game with some light command shell elements. Similar caveat applies as with the aforementioned *Hacknet*. |
| [*trAInsported*](https://github.com/Germanunkol/trAInsported) | "The near future: Trains are no longer controlled by humans. Instead, artificial intelligence is used to handle traffic. Program the best AI, beat challenges on various maps and watch it fight other AIs in live, online matches!" Online server unfortunately no longer available. |
| *Tunnet* ([Steam](https://store.steampowered.com/app/2286390/Tunnet/) / [itch.io](https://puzzled-squid.itch.io/tunnet)) | Work as a lonely technician in an underground facility by building, optimizing and debugging a sprawling computer network. |
| [*Turing Complete*](https://turingcomplete.game/) | Like a gamified version of [*The Elements of Computing*](https://www.nand2tetris.org/) by Noam Nisan and Shimon Schocken, or at least the first half or so thereof. Covers the universal NAND gate all the way up to assembly through puzzles at progressively higher levels of abstraction. |
| [*Typhon*](https://typhon.game/) | Multi-player RTS where you deploy bots driven by Python code to wage war on a moon filled with rare resources and ancient secrets but too harsh and unforgiving for humanity to land on directly. |
| [*Virtual Circuit Board*](https://www.virtualcircuitboard.com/) | Sandbox-only, drawing based digital logic simulator which requires at least basic prior knowledge of the subject matter. Includes the ability to define custom assembly instructions. |
| [*while True: learn()*](https://luden.io/wtl/) | Use machine learning through visual programming to solve puzzles, create a cat-to-human translator and amass a fortune. |
| [*YENDOR*](https://olifog.itch.io/yendor) | Rogue- and Zachlike programming game where you send a bot into a deep dungeon, fighting enemies and buying upgrades on a quest to uncover the mystery of the Wizard of Yendor. |
| [*You Are the Code*](https://thinkygames.com/games/you-are-the-code/) | Coding puzzle games where you can't type but instead have to solve the puzzles by rearranging existing lines. |

## Recent Games, Mobile

| Title | Description and Notes |
|-------|-----------------------|
| *Automaton* ([Android](https://play.google.com/store/apps/details?id=com.JeremyFriesen.AutomationInc)) | Program the titular android, named Auto, to work in a factory using a C-like syntax. |
| *CHRONOS I* ([iOS](https://apps.apple.com/us/app/chronos-i/id6795232566)) | Hacking escape room that takes you from PDP-11 Unix to Linux in the present day. |
| *CHRONOS II* ([Android](https://play.google.com/store/apps/details?id=com.chronosgame.deux) / [iOS](https://apps.apple.com/us/app/chronos-ii/id6794745230)) | Sequel to *CHRONOS I* that takes you through various secured systems, even including a Cold War satellite. |
| *CRUMB Circuit Simulator* ([iOS](https://apps.apple.com/gb/app/crumb/id1639868071)) | See above for description. |
| *Gladiabots* ([Android](https://play.google.com/store/apps/details?id=com.GFX47.Gladiabots) / [iOS](https://apps.apple.com/app/gladiabots/id1469623947)) | See above for description. |
| *Human Resource Machine* ([Android](https://play.google.com/store/apps/details?id=com.tomorrowcorporation.humanresourcemachine) / [iOS](https://apps.apple.com/us/app/human-resource-machine/id1005098334)) | See above for description. |
| *LightBot* ([iOS](https://apps.apple.com/us/app/light-bot/id657638474)) | Algorithmically light up floor tiles with a robot in a game that teaches procedures, loops and conditionals. |
| *LightBot Jr* ([iOS](https://apps.apple.com/us/app/lightbot-jr-coding-puzzles-for-ages-4/id858640629)) | Similar to *LightBot* but a bit easier and targeted at a younger audience. |
| *SpriteBox Coding* ([iOS](https://apps.apple.com/us/app/light-bot/id1270538471)) | From the makers of *LightBot* and *LightBot Jr*, with the novel approach of starting with a visual programming language that gives way to real Swift code as you progress. |
| *Swift Playgrounds* ([iPad](https://apps.apple.com/app/id908519492)) | An official coding education app from Apple that teaches the use of Swift and SwiftUI in an interactive 3-D world. |
| *TIS-100P* ([iPad](https://apps.apple.com/app/tis-100p/id1070879899)) | See above for description. |
| *7 Billion Humans* ([iOS](https://apps.apple.com/us/app/7-billion-humans/id1393923918)) | See above for description. |

## Recent Games, Browser- or Server-Based

| Title | Description and Notes |
|-------|-----------------------|
| [*Artifacts MMO*](https://artifactsmmo.com/) | MMORPG where you control your characters using a language-neutral JSON API. |
| [*Bitburner*](https://github.com/bitburner-official/bitburner-src) | Cyberpunk incremental game where the player writes asynchronous JavaScript code to profit and progress through a variety of different means, hacking of course being a very important one. |
| [*BOX-256*](http://box-256.com/) | Write in a very minimalistic assembly language in order to pass graphical display tests. |
| [*Battlecode*](https://www.battlecode.org/) | "MIT's premier programming competition"! An annual compeition held each January where teams of programmed virtual robots face off 1v1 with the possibility of cash prizes. (See website for further details and conditions.) |
| [*Blockly*](https://blockly.games/) | Online educational games using the visual programming engine underlying the famous Scratch language (since version 3.0). |
| [*CheckiO*](https://checkio.org/) | Hop from one island to another while playing coding games in Python or TypeScript to advance your journey. |
| [*CHRONOS*](https://www.chronos-game.com/) | The aforementioned *CHRONOS* games but online. |
| [*CODE4WIN*](https://code4win.com/) | Browser-based programming game platform where you solve puzzles using JavaScript and, if you desire, optimize your solutions in order to climb the leaderboard. Currently has only one challenge, the elevator game, at the time of this commit. Not to be confused with the C-based computer science education site named [codeforwin.*org*](https://codeforwin.org/). |
| [*Code Games*](http://codegames.io) | Commercial offering geared towards learning about programming and cloud collaboration through quick two-hour tournaments. Your goal is to shoot down as many enemy spaceships as possible while preserving your own. The game uses what appears to be a custom language influenced by JavaScript and Ruby. |
| [*CodeMonkey*](https://www.codemonkey.com/) | Award-winning educational game platform teaching CoffeeScript and Python to a K-8 student audience. |
| [*CodinGame*](https://www.codingame.com/) | Site with numerous gamified puzzles including timed challenges and code golf challenges. Play and even maybe get hired with 25 programming languages, including Python, JavaScript, TypeScript, Java and C++. |
| [*corewars8086_js*](https://shooshx.github.io/corewars8086_js/) | *Core War* in a browser with full-featured GUI editor, assembler and debugger. |
| [*CSS Diner*](http://flukeout.github.io/) | Learn CSS selectors by clearing items from a table at a diner. |
| [*Cube Composer*](https://david-peter.de/cube-composer/) | Stack colored cubes using functional programming principles. |
| [*The Deadlock Empire*](https://deadlockempire.github.io/) | Play the evil scheduler and step through threads one instruction at a time to break code that thinks it is thread-safe. A sharp, free lesson in race conditions, locks, and semaphores. |
| [*Elevator Saga*](http://play.elevatorsaga.com/) | A game where, fittingly, the goal is to deliver elevator passengers in a timely manner using JavaScript. |
| [*Flexbox Defense*](http://www.flexboxdefense.com/) | A tower defense game where you have to position your towers using the Flexbox layout method of CSS. |
| [*Flexbox Froggy*](http://flexboxfroggy.com/) | Help Froggy and his other frog friends land on color-matched lily pads using CSS Flexbox. |
| [*Flexbox Zombies*](https://mastery.games/post/flexboxzombies2/) | Mow down an onslaught of horrendous zombies with nothing more than a crossbow and, of course, Flexbox. |
| [*generals.bot*](https://www.generals.bot/) | Build bots to dominate the fast-paced game of defense and conquest [*generals.io*](https://generals.io/). |
| [*Graphomata*](https://graphomata.com/) | See above for description. |
| [*Grid Critters*](https://gridcritters.com/) | Short gamified course on CSS Grid spanning ten days. Costs 89 USD for lifetime access at the time of writing. |
| [*Grid Garden*](https://cssgridgarden.com/) | Use CSS Grid to grow and take care of a garden full of yummy carrots. |
| [*Leek Wars*](https://leekwars.com/) | Be a farmer and send your leeks into the ~~bloody~~ oniony fray to become the new emperor or empress. Runs on LeekScript, a custom imperative and object-oriented language that is weakly typed and inspired by JavaScript and PHP. |
| [*Lowpoint*](https://learnmlbydoing.dev/lowpoint) | Write Python to steer survey probes across a planet and find its lowest point, over 20 missions or in the Outpost, a sandbox with upgrades similar to *The Farmer Was Replaced*. Teaches gradient descent along the way. Free, no account needed. |
| [*Manufactoria*](http://pleasingfungus.com/Manufactoria/) | A game about "putting robots \[more specifically a kind of finite automata\] in their place". Old Flash game, but still appears to work on Kongregate through Ruffle. |
| [*Microcorruption*](https://microcorruption.com/) | Learn about memory corruption from basics using an online debugger for Texas Instruments' MSP430 16-bit microcontroller. Use assembly code to hack locking mechanisms in order to steal "[Cy Yombinator](https://www.ycombinator.com/)" bearer bonds worth billions. Included here because it is distinctly more gamified than other CTF challenges. |
| [*NandGame*](http://nandgame.com/) | A game where you start from the humble NAND gate and build all the way to a more or less full-fledged processor. Inspired by the book and course [*nand2tetris*](https://www.nand2tetris.org/), or *From NAND to Tetris: Building a Modern Computer from First Principles*. |
| [*Playhire*](https://www.playhire.online/) | Free, no-sign-up browser games for coding interview prep, covering CSS Flexbox and Grid, DSA, JavaScript, OOP, and system design, with XP, a leaderboard, and certificates. |
| [*Programming Game*](https://programming-game.com/) | Real time survival MMORPG where player characters are of course programmed. Includes a demo demonstrating how to play. Can be played entirely in the browser or through a locally developed client that imports and uses the NPM module [programming-game](https://www.npmjs.com/package/programming-game). |
| [*radarcontrol.io*](https://radarcontrol.io/) | Air traffic control game that can be controlled either manually or (of course) programmed with JavaScript. Direct aircraft both in the sky and on the ground with 170+ airspaces and 300+ airports from throughout the world. |
| [*Regex Crossword*](https://regexcrossword.com/) | Crossword puzzles featuring regex elements instead of only just literal characters. Starts easy and becomes mind-bendingly difficult with player-contributed puzzles. |
| [*Regex Hunter*](https://regexhunter.com/) | A new regex puzzle every day: write one pattern that catches every target and spares every decoy, in as few characters as you can. Also has practice packs, an archive of past dailies, community-made hunts and real-time multiplayer sprees. Free, and no account is needed for the daily. |
| [*regexle*](https://regexle.com/) | Another regex crossword offering, this time with hundreds of puzzles in a hexagonal grid format. |
| [*RoboZZle*](https://www.robozzle.com/beta/) | Program robots to collect all items from a tri-colored 2-D field. Was initially written for Microsoft Silverlight but now has a JavaScript beta. |
| [*Ruby Warrior*](https://palkan.github.io/ruby-warrior/) | Learn Ruby in the form of an RPG with character graphics reminiscent of games like [*NetHack*](https://www.nethack.org/) and [*Dungeon Crawl Stone Soup*](https://crawl.develz.org/). |
| [*Schemaverse*](https://github.com/Abstrct/Schemaverse) | Space strategy game where the player either enters SQL commands (more specifically Postgres PL/pgSQL) to order units or writes an AI to carry out those commands itself. Used to be available as a website and is now only available as a GitHub repository. Author advises you that the setup may be very insecure, as it was made to learn about Postgres, and not to run it on anything important. |
| [*Service Workies*](https://serviceworkies.com/) | Learn how to use service workers for progressive web apps (PWAs) as a service worker named Kolohe yourself and slay the dragons of PWA pitfalls (~~179 USD~~ **FREE**). |
| [*ServiceIT: You can do IT*](https://store.steampowered.com/app/2194730/ServiceIT_You_can_do_IT/) | IT simulator including elements like network configuration and (currently simplified, visual) programming. Test your wits not against end users' problems alone but also against a hacker who wants to ruin your day. |
| [*SpaceTraders API*](https://spacetraders.io/) | Language-agnostic space trading game  using a RESTful API. Like [*Elite*](https://en.wikipedia.org/wiki/Elite_(video_game)) for mega-nerds but there are no pirates or Thargoids to worry about (yet). |
| [*SQL Murder Mystery*](https://mystery.knightlab.com/) | Query a police database with SQL to track down a killer. Made by Northwestern University's Knight Lab and free to play in the browser. |
| [*Terminal Escape*](https://rmkubik.itch.io/terminal-escape) | Not the same as *Terminal ESC*, mentioned above, but appears to be a similar concept. |
| [*Tynker*](https://www.tynker.com/) | Widely acclaimed and gamified platform for learning programming geared towards a K-8 audience. Includes lessons on topics such as Scratch-inspired visual programming, Python and JavaScript with applications like Minecraft modding and machine learning. |
| [*Untrusted*](https://untrustedgame.com) | Help Dr. Eval escape a dark and confusing roguelike reality with the power of JavaScript but beware: only few ways to do so will be open to you in every level. |
| [*Vim Adventures*](https://vim-adventures.com/) | Finally learn how to exit Vim and so much more while saving Textland. Starts at 35 USD for 6 months access. |
| [*VimGolf*](https://www.vimgolf.com/) | [Code golf](https://en.wiktionary.org/wiki/code_golf) but for Vim specifically.  |
| [*Vindinium*](https://github.com/ornicar/vindinium) | Multi-player turn-based dungeon crawling game where your goal as one of several competing player characters is to program yourself to accumulate more gold than the others. Fight goblins and other players to take control of gold mines and spend your gold at the tavern to regain your health on your way to the top. The website is no more and the domain is owned by "Internet parasites". The repository is now also in read-only mode. |
| [*WarriorJS*](https://warriorjs.com/) | "Code your way through dungeons, prove your skills, and get hired." Using JavaScript of course. The website including anything like getting hiring offers appears to have stagnated but some challenges are still present at least. |
| [*WebTerm Learn*](https://learn.webterm.app/en/courses) | Learn the Linux command line, Git, Vim and tmux on an adventure map: each course is a land that opens as you progress, a companion creature grows as you clear lessons, and every lesson ends in exercises in a simulated terminal in the browser. Free; an account is needed after the first lesson of each course. |
| [*Yare*](https://yare.io/) | Program your cats to wipe out the opponent's cats (controlled by either a bot or another human) with JavaScript. The game features an ELO ranking system. |

## Recent Games, Console

| Title | Description and Notes |
|-------|-----------------------|
| *Automachef* ([Switch](https://www.nintendo.com/us/store/products/automachef-switch/)) | See above for description. |
| *Autonauts* ([PS4 / PS5](https://store.playstation.com/en-gb/product/EP4395-PPSA03447_00-AUTONAUTSPS5EU00) / [Switch](https://www.nintendo.com/en-gb/Games/Nintendo-Switch-download-software/Autonauts-2220185.html) / [Xbox One / Xbox Series X/S](https://www.xbox.com/en-GB/games/store/autonauts/9PML6GRKCQ00)) | See above for description. |
| *Carnage Heart* ([PlayStation](https://en.wikipedia.org/wiki/Carnage_Heart)) | Turn-based tactics game where you command a team of mechas using flowcharts in order to reclaim Jupiter's moons from an evil corporation called Drakken. |
| *7 Billion Humans* ([Switch](https://www.nintendo.com/games/detail/7-billion-humans-switch/)) | See above for description. |

<!-- reversing.kr category TBD -->
<!-- Riddles.io -->
<!-- Empire of Code -->
<!-- God Is A Cube -->
<!-- Search through Google Play Store -->
<!-- Remaining Steam entries -->
<!-- More generally, searches for "Zachlike" and "programming", and the "progamming" tag on itch.io all bring up more games, most of which are actually programming games. Similar searches/tags on GOG and Steam also bring up more games. -->
