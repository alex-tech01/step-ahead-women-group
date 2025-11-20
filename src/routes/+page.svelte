<script>
    const navLinks = [
        { href: "/", label: "Home" },
        { href: "/about", label: "About" },
        { href: "/programs", label: "Programs" },
        { href: "/get-involved", label: "Get Involved" },
        { href: "/contact", label: "Contact" },
    ];
</script>

<div class="page">
    <header>
        <div class="logo">
            <span class="logo-mark">SA</span>
            <div>
                <h1>Step Ahead Women Group</h1>
                <p>Empowering women. Lifting communities.</p>
            </div>
        </div>

        <nav>
            {#each navLinks as link}
                <a href={link.href}>{link.label}</a>
            {/each}
        </nav>
    </header>

    <main>
        <section class="hero">
            <h2>Take the next step ahead.</h2>
            <p>
                Step Ahead Women Group is a community of women committed to
                personal growth, economic empowerment and lifting one another.
            </p>

            <div class="hero-actions">
                <a class="primary" href="/get-involved">Join the community</a>
                <a class="secondary" href="/programs">Explore our programs</a>
            </div>
        </section>

        <section class="grid">
            <article>
                <h3>Women Development</h3>
                <p>
                    Skills training, mentorship and resources to help women grow
                    in their careers, businesses and personal lives.
                </p>
            </article>

            <article>
                <h3>Contribution to Society</h3>
                <p>
                    Community outreach and projects that create meaningful
                    community impact.
                </p>
            </article>

            <article>
                <h3>Lifting One Another</h3>
                <p>
                    A strong support network where women uplift and encourage
                    each other to thrive.
                </p>
            </article>

            <article>
                <h3>Empowerment & Leadership</h3>
                <p>
                    Leadership development, confidence building and
                    opportunities to take the lead in community initiatives.
                </p>
            </article>
        </section>
    </main>

    <footer>
        <p>
            © {new Date().getFullYear()} Step Ahead Women Group. All rights reserved.
        </p>
    </footer>
</div>

<style>
    :global(body) {
        margin: 0;
        font-family:
            system-ui,
            -apple-system,
            BlinkMacSystemFont,
            "Segoe UI",
            sans-serif;
        background: #0f172a;
        color: #e5e7eb;
    }

    .page {
        min-height: 100vh;
        display: flex;
        flex-direction: column;
    }

    header {
        display: flex;
        align-items: center;
        justify-content: space-between;
        padding: 1.5rem 2rem;
        border-bottom: 1px solid rgba(148, 163, 184, 0.3);
        background: rgba(15, 23, 42, 0.8);
        position: sticky;
        top: 0;
        backdrop-filter: blur(12px);
    }

    .logo {
        display: flex;
        align-items: center;
        gap: 0.75rem;
    }

    .logo-mark {
        width: 42px;
        height: 42px;
        border-radius: 999px;
        display: flex;
        justify-content: center;
        align-items: center;
        background: linear-gradient(135deg, #f97316, #ec4899);
        font-weight: bold;
    }

    nav {
        display: flex;
        gap: 1rem;
    }

    nav a {
        color: #cbd5f5;
        text-decoration: none;
        padding: 0.4rem 0.8rem;
        border-radius: 0.75rem;
    }

    nav a:hover {
        background: rgba(255, 255, 255, 0.1);
    }

    main {
        max-width: 1100px;
        margin: 0 auto;
        padding: 3rem 2rem;
    }

    .hero {
        margin-bottom: 3rem;
        max-width: 650px;
    }

    .hero h2 {
        font-size: 2.75rem;
        background: linear-gradient(135deg, #f97316, #ec4899);
        -webkit-background-clip: text;
        color: transparent;
    }

    .hero-actions {
        margin-top: 1.5rem;
        display: flex;
        gap: 1rem;
    }

    .primary {
        background: linear-gradient(135deg, #f97316, #ec4899);
        color: #0f172a;
        padding: 0.7rem 1.4rem;
        border-radius: 999px;
        text-decoration: none;
    }

    .secondary {
        padding: 0.7rem 1.4rem;
        border-radius: 999px;
        border: 1px solid rgba(148, 163, 184, 0.4);
        text-decoration: none;
        color: #e5e7eb;
    }

    .grid {
        display: grid;
        gap: 1.5rem;
        grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    }

    .grid article {
        padding: 1.5rem;
        border: 1px solid rgba(148, 163, 184, 0.4);
        background: rgba(15, 23, 42, 0.9);
        border-radius: 1rem;
    }

    footer {
        text-align: center;
        padding: 1rem;
        border-top: 1px solid rgba(148, 163, 184, 0.4);
        color: #9ca3af;
    }
</style>
