<svelte:head>
    <title>Get Involved | Step Ahead Women Group</title>
</svelte:head>

<section class="page">
    <h1>Get Involved</h1>
    <p>
        Whether you want to join as a member, volunteer your time or partner
        with us, there is a place for you at Step Ahead Women Group.
    </p>

    <div class="grid">
        <article>
            <h2>Become a Member</h2>
            <p>
                Join a community of women committed to growth, accountability
                and positive impact.
            </p>
            <ul>
                <li>Access to trainings and events</li>
                <li>Supportive peer network</li>
                <li>Opportunities to lead initiatives</li>
            </ul>
        </article>

        <article>
            <h2>Volunteer</h2>
            <p>
                Give your time, skills or resources to support our projects and
                community outreach activities.
            </p>
            <ul>
                <li>Event organisation</li>
                <li>Mentoring younger women</li>
                <li>Supporting outreach projects</li>
            </ul>
        </article>

        <article>
            <h2>Partner with Us</h2>
            <p>
                Organisations and individuals can sponsor programs, host
                trainings or collaborate on impactful initiatives.
            </p>
            <ul>
                <li>Corporate partnerships</li>
                <li>Training and mentorship support</li>
                <li>Project sponsorship</li>
            </ul>
        </article>
    </div>

    <p class="cta">
        Ready to take the next step? <a href="/contact">Contact us</a> and we will
        respond with more details.
    </p>
</section>

<style>
    .page {
        max-width: 900px;
        margin: 0 auto;
        padding: 3rem 1rem;
    }
    .grid {
        display: grid;
        gap: 1.5rem;
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        margin-top: 2rem;
    }
    article {
        border-radius: 1rem;
        border: 1px solid rgba(148, 163, 184, 0.4);
        padding: 1.5rem;
        background: rgba(15, 23, 42, 0.9);
    }
    h1 {
        font-size: 2rem;
        margin-bottom: 0.75rem;
    }
    h2 {
        font-size: 1.2rem;
        margin-bottom: 0.5rem;
    }
    p,
    li {
        line-height: 1.7;
        color: #e5e7eb;
    }
    ul {
        padding-left: 1.2rem;
    }
    .cta {
        margin-top: 2.5rem;
        font-weight: 500;
    }
    .cta a {
        color: #fb923c;
        text-decoration: none;
    }
</style>
