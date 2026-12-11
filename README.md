# Fashalla: Vinyl Simulator

<h1> So, what is it? </h1>
Fashalla takes its inspiration from Izotope's "Vinyl" plugin, with concepts such as warbling and age simulation, and adds a few additional spices and provides it in a platform agnostic way.
It currently achieves through being a JSFX plugin that you can run inside REAPER, or through other DAWs via tools like YSFX
Being a JSFX, it is a small, single and lightweight file and can achieve mostly the same result as Vinyl but again, with a few tweaks.

<h2> Installation </h2>
Installation instructions will vary based on usecase and operating system
<h3>
  Reaper <i class="fa-sharp-duotone fa-regular fa-scythe"></i>

</h3>
<div>
  1. Linux: Download and save the file to your `~/.config/REAPER/Effects` folder
</div>
<div>
  2. Windows: Download and save the file to your `C:\Users\<your-Windows-username>\AppData\Roaming\REAPER\Effects` folder
</div>
<div>
  3. MacOS: Download and save the file to your `~/Library/Application Support/REAPER/Effects` folder
</div>
<div>
  4. WINE: WINE most commonly uses `~/.wine/drive_c/users/<your-Unix-username>/Application Data/REAPER/Effects` or `~/.wine/drive_c/users/<your-Unix-username>/AppData/Roaming/REAPER/Effects` you'll have to see which it is for yourself and place the JSFX file there 
</div>
<div>
  5. Bottles: Bottles handles the path a bit differently, the file most commonly will need to live in `~/.var/app/com.usebottles.bottles/data/bottles/bottles/<bottle-name>/drive_c/` but you may have to look up exactly where it is in your DAW settings
</div>
<h3>
  Other
</h3>
<div>
  1. YSFX: Download and save the file into a custom folder. Based on my searches, it seems that YSFX will grab JSFX plugins straight out of REAPER's default folders I highlighted above, but it seems that for YSFX overall, you basically have to do this manually.
</div>
<div>
  2. The Rest: As time goes on, more formats get released, and tech changes, I will add additional instructions for installation; So check back frequently for when those changes come!
</div>

<h2> Features <i class="fa-solid fa-sliders"></i></h2>
<h4> Age </h4>
<div>
  Age simulates a set year of vinyl through different EQ curves, saturation, and so on.
  The currently available years are 1930, 1950, 1970, 1990, and 2000 (Just like Izotope)
</div>
<h4> Warp </h4>
<div>
  Warp is your standard pitch warping tool, allowing you to simulate a vinyl record being warped and worn.
</div>
<h4> Damage </h4>
<div>
  Damage is similar to Vinyl Scratch parameter but with major some differences.
  First of all, we have two different types of Damage, Scracths and Missing Bits:
    <h6> Scratch </h6>
    <div>
      Scratch simulates... scratches, small bits of damage on the simulated vinyl record. These scratches will repeat on every "rotation", allowing the user to select how many are present on the "vinyl"
    </div>
    <h6> Missing Bits </h6>
    <div>
      Missing bits simulates little chunks of the vinyl record missing. I could make this sound more realistic (and maybe someday will!) but for now, it acts almost more like a trance gate, with a handful of preset gate patterns.
      Feel free to suggest changes to this if you want lol.
    </div>
    <h6> Both </h6>
    <div>
      You can actually have both going at the same time and really destroy your sound. That's pretty much all it is lol.
    </div>
<h4> Noise </h4>
<div>
  It's what it says on the tin. It's a noise generator with a couple of flavors: White, Pink, Brown and Red.
</div>
  <h6> White </h6>
  <div>
    It's literally white noise. All audible frequencies to the human ear, all at once. It's beautiful.
  </div>
  <h6> Pink </h6>
  <div>
    Pink noise cuts off the white noise at about 10kHz in a gradual low-pass curve
  </div>
  <h6> Brown </h6>
  <div>
    Brown noise is even darker, rolling off to about 4.1kHz
  </div>
  <h6> Red </h6>
  <div>
    I've seen Red be a lighter noise, but in this case, Claude made it a slightly brighter pink noise basically, rolled off but with a bit more sizzle.
  </div>
<h4> Luck </h4>
  <div>
    Luck is a randomizer, that randomizes all the parameters, (except for the input and output volume, because of course), according to a set number of bars, which you can select.
    The bars parameter is auto-synced to your DAW's tempo, so no need to worry about tempo or timing getting weird.
</div>
<h2> How this was made <i class="fa-solid fa-computer"></i> </h2>
  So if you noticed, this is vibe coded. I directed and came up with all of the ideas, but I did not write this code.
  I plan to learn EEL2 and clean up this code beyond what little I have already done (so far just making comments easier to read) but for now, I am a barebones beginner in Python, and novice to maybe intermediate in HTML and CSS.
  So for now, I am using what Claude makes as a base while I learn more about how these things work. This plugin would not be possible without AI so I'm grateful for the help, and hope to learn more and use it as a tool to help along the process.
  Human contributions are 100% welcome and encouraged! If the whole thing could ever be re-written by me or someone else, all the better! But for now, I hope you can enjoy this plugin for what it is.
<h2> License <i class="fa-solid fa-book-open-reader"></i></h2>
  <div>
    This software is under the GPLv2 license, as I wanna allow as much freedom as possible, without the risks associated with BSD and MIT-licenses. But I don't really wanna be a stickler overall. Just follow he license, it's pretty allowable and if there's a commonplace use that isnt outlined there, like stuff revolving around YouTube videos, then go for it.
  </div>
</div>
