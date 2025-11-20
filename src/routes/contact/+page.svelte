<script>
    let name = "";
    let email = "";
    let message = "";
    let submitted = false;

    function handleSubmit() {
        submitted = true;
    }
</script>

<svelte:head>
    <title>Contact | Step Ahead Women Group</title>
</svelte:head>

<section class="page">
    <h1>Contact Us</h1>
    <p>
        Have a question, idea or would like to partner with us? Send us a
        message and we will get back to you.
    </p>

    {#if submitted}
        <p class="success">
            Thank you for reaching out! We have received your message.
        </p>
    {/if}

    <form on:submit|preventDefault={handleSubmit}>
        <label>
            Name
            <input type="text" bind:value={name} required />
        </label>

        <label>
            Email
            <input type="email" bind:value={email} required />
        </label>

        <label>
            Message
            <textarea rows="5" bind:value={message} required></textarea>
        </label>

        <button type="submit">Send Message</button>
    </form>
</section>

<style>
    .page {
        max-width: 700px;
        margin: 0 auto;
        padding: 3rem 1rem;
    }
    h1 {
        font-size: 2rem;
        margin-bottom: 0.75rem;
    }
    p {
        line-height: 1.6;
        color: #e5e7eb;
    }
    form {
        margin-top: 2rem;
        display: flex;
        flex-direction: column;
        gap: 1rem;
    }
    label {
        display: flex;
        flex-direction: column;
        font-size: 0.95rem;
        gap: 0.4rem;
    }
    input,
    textarea {
        padding: 0.6rem 0.75rem;
        border-radius: 0.5rem;
        border: 1px solid rgba(148, 163, 184, 0.6);
        background: rgba(15, 23, 42, 0.9);
        color: #e5e7eb;
    }
    button {
        align-self: flex-start;
        padding: 0.7rem 1.5rem;
        border-radius: 999px;
        border: none;
        font-weight: 500;
        cursor: pointer;
        background: linear-gradient(135deg, #f97316, #ec4899);
        color: #0f172a;
    }
    .success {
        margin-top: 1rem;
        padding: 0.75rem 1rem;
        border-radius: 0.5rem;
        background: rgba(16, 185, 129, 0.15);
        border: 1px solid rgba(16, 185, 129, 0.5);
    }
</style>
