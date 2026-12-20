title: Projects
hide: [navigation, toc]

<div class="projects">
  <link rel="stylesheet" href="static/projects.css">
  <div class="projects-heading">
    <h1>Projects</h1>
    <nav aria-label="Project categories">
      <a href="#apps">Apps</a>
      <a href="#libraries">Libraries</a>
      <a href="#cli-tools">Command-line tools</a>
      <a href="#creative">Games &amp; creative coding</a>
    </nav>
  </div>

  <h2 id="apps">Desktop &amp; web apps</h2>
  <div class="project-grid showcase">
    <article>
      <img class="preview" src="static/apiary.png" alt="Apiary workspace with several requests open side by side">
      <div>
        <h3>
          <a href="https://rprtr258.github.io/apiary/">Apiary</a>
          <a class="github" href="https://github.com/rprtr258/apiary" aria-label="Apiary on GitHub"></a>
        </h3>
        <p>Send HTTP requests, query databases and explore gRPC and Redis from one desktop app.</p>
      </div>
    </article>
    <article>
      <img class="preview jqplay" src="static/jqplay.jpg" alt="A jq filter that extracts names from JSON">
      <div>
        <h3>
          <a href="https://rprtr258.github.io/jqplay/">jqplay</a>
          <a class="github" href="https://github.com/rprtr258/jqplay" aria-label="jqplay on GitHub"></a>
        </h3>
        <p>Run jq filters on JSON directly in your browser.</p>
      </div>
    </article>
    <article>
      <img class="preview" src="static/tooda.png" alt="Tasks connected by dependency arrows">
      <div>
        <h3>
          <a href="https://rprtr258.github.io/tooda/"><img src="static/tooda.ico" alt="">Tooda</a>
          <a class="github" href="https://github.com/rprtr258/tooda" aria-label="Tooda on GitHub"></a>
        </h3>
        <p>Plan tasks on a graph and see what’s blocking each one.</p>
      </div>
    </article>
  </div>

  <h2 id="libraries">Libraries</h2>
  <div class="project-grid">
    <article>
      <code>cli.Construct[<b>Config</b>]()</code>
      <div>
        <h3>
          <a href="https://rprtr258.github.io/cli/">cli</a>
          <a class="github" href="https://github.com/rprtr258/cli" aria-label="cli on GitHub"></a>
        </h3>
        <p>Define a Go command once to generate its parser, help text and shell completions.</p>
      </div>
    </article>
    <article>
      <code>fun.Contains(n, <i>2</i>, <i>3</i>, <i>5</i>)</code>
      <div>
        <h3><a class="github" href="https://github.com/rprtr258/fun">fun</a></h3>
        <p>Work with slices, iterators and optional values in Go.</p>
      </div>
    </article>
    <article>
      <code>assert.Equal(t, got, want)</code>
      <div>
        <h3><a class="github" href="https://github.com/rprtr258/assert">assert</a></h3>
        <p>See exactly where Go test results differ, down to individual fields.</p>
      </div>
    </article>
  </div>

  <h2 id="cli-tools">Command-line tools</h2>
  <div class="project-grid">
    <article>
      <code><b>$</b> pm run -f pm.yaml</code>
      <div>
        <h3>
          <a href="https://rprtr258.github.io/pm/"><img src="static/pm.svg" alt="">pm</a>
          <a class="github" href="https://github.com/rprtr258/pm" aria-label="pm on GitHub"></a>
        </h3>
        <p>Keep Linux processes running, tail their logs and monitor them in a terminal dashboard.</p>
      </div>
    </article>
    <article>
      <code><b>$</b> md --help</code>
      <div>
        <h3><a class="github" href="https://github.com/rprtr258/md"><img class="markdown" src="static/markdown.svg" alt="">md</a></h3>
        <p>Extract sections, list links and lint Markdown files from the terminal.</p>
      </div>
    </article>
    <article>
      <code><b>$</b> rwenv -e .env go run main.go</code>
      <div>
        <h3><a class="github" href="https://github.com/rprtr258/rwenv">rwenv</a></h3>
        <p>Layer environment files and run a command with the combined settings.</p>
      </div>
    </article>
  </div>

  <h2 id="creative">Games &amp; creative coding</h2>
  <div class="project-grid showcase">
    <article>
      <img class="preview" loading="lazy" src="static/magnum-opus.webp" alt="A wizard stands before a glowing portal">
      <div>
        <h3>
          <a href="https://rprtr258.github.io/sem-proj/">Magnum Opus</a>
          <a class="github" href="https://github.com/rprtr258/sem-proj" aria-label="Magnum Opus on GitHub"></a>
        </h3>
        <p>Build a wand from 64 runes and survive five waves across three realms.</p>
      </div>
    </article>
    <article>
      <img class="preview" loading="lazy" src="static/snow-js.jpg" alt="Galaxy effect in the snow-js playground">
      <div>
        <h3>
          <a href="https://rprtr258.github.io/snow-js/">snow-js</a>
          <a class="github" href="https://github.com/rprtr258/snow-js" aria-label="snow-js on GitHub"></a>
        </h3>
        <p>Tune snowfall, galaxies and other browser effects in a live playground.</p>
      </div>
    </article>
    <article>
      <img class="preview" loading="lazy" src="static/gena.png" alt="Julia set fractal">
      <div>
        <h3><a class="github" href="https://github.com/rprtr258/gena">gena</a></h3>
        <p>Create generative art in Go with curves, noise and fractals.</p>
      </div>
    </article>
    <article>
      <img class="preview emote" loading="lazy" src="static/emotes.webp" alt="Two Twitch emotes combined into an animation">
      <div>
        <h3><a class="github" href="https://github.com/rprtr258/twitch-emotes-modifier-plugin">Twitch Emotes Modifier</a></h3>
        <p>Combine and animate emotes with a tiny stack language.</p>
      </div>
    </article>
    <article>
      <img class="preview" loading="lazy" src="static/fimgs.png" alt="An image rendered with a Hilbert curve">
      <div>
        <h3>
          <a href="https://rprtr258.gitbook.io/fimgs/">fimgs</a>
          <a class="github" href="https://github.com/rprtr258/fimgs" aria-label="fimgs on GitHub"></a>
        </h3>
        <p>Turn photos into palettes, patterns and Hilbert curves from the command line.</p>
      </div>
    </article>
  </div>
</div>
