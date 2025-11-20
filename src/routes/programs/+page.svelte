<svelte:head>
    <title>Programs | Step Ahead Women Group</title>
</svelte:head>

<section class="page">
    <h1>Our Programs</h1>
    <p>
        We design programs that focus on practical skills, confidence building
        and real community impact.
    </p>

    <div class="programs">
        <article>
            <h2>Skills & Entrepreneurship</h2>
            <p>
                Training on business basics, financial literacy, marketing and
                digital tools to help women start and grow income-generating
                activities.
            </p>
        </article>

        <article>
            <h2>Mentorship Circles</h2>
            <p>
                Small groups led by experienced women who provide guidance,
                accountability and encouragement.
            </p>
        </article>

        <article>
            <h2>Community Outreach</h2>
            <p>
                Volunteer activities, charity drives and projects that support
                vulnerable women, girls and families.
            </p>
        </article>

        <article>
            <h2>Leadership & Confidence</h2>
            <p>
                Workshops and events that help women find their voice, lead
                initiatives and show up boldly in different spaces.
            </p>
        </article>
    </div>
</section>

<style>
    .page {
        max-width: 900px;
        margin: 0 auto;
        padding: 3rem 1rem;
    }
    .programs {
        display: grid;
        gap: 1.5rem;
        grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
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
    p {
        line-height: 1.7;
        color: #e5e7eb;
    }
</style>
