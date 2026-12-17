<img width="100%" src="./profile/hero.svg" alt="Angelo Gomez · Senior Engineer at Coforge · Java, banking and enterprise integration · Lima, Peru">

<p align="center">
  <a href="https://www.linkedin.com/in/angelogota/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-1769AA?style=for-the-badge"></a>
  <a href="https://www.angelogomez.com/"><img alt="Personal website" src="https://img.shields.io/badge/AngeloGomez.com-164740?style=for-the-badge"></a>
  <a href="https://github.com/AngelGota?tab=repositories"><img alt="Explore repositories" src="https://img.shields.io/badge/Repositories-393568?style=for-the-badge&logo=github"></a>
</p>

<p align="center">
  I build Java services for banking platforms, from API design to deployment on Azure.<br>
  I share practical examples of BIAN, OpenAPI and event-driven integration.
</p>

<p align="center">
  <img width="380" src="https://skillicons.dev/icons?i=java,spring,kafka,postgres,azure,docker,kubernetes,githubactions&theme=dark" alt="Java, Spring, Kafka, PostgreSQL, Azure, Docker, Kubernetes and GitHub Actions">
</p>

<img width="100%" src="./profile/divider.svg" alt="">

### Selected projects

<p align="center">
  <a href="https://github.com/AngelGota/java-banking-enginner"><img width="49%" src="./profile/bank.svg" alt="Java Banking · BIAN and OpenAPI examples"></a> <a href="https://github.com/AngelGota/spring-reactor-project"><img width="49%" src="./profile/reactor.svg" alt="Project Reactor · Spring, Mono and Flux"></a>
</p>

<details>
<summary><strong>API walkthrough</strong> · Trace a customer lookup</summary>

<img width="100%" src="./profile/request.svg" alt="Simulated customer lookup. A mobile app sends a GET request through Azure API Management to a Quarkus service backed by PostgreSQL. The response travels back to the app.">

<details>
<summary><strong>API challenge</strong> · The database times out. Should the app see a 404?</summary>

**No.** A timeout tells us the lookup failed. We still don't know whether customer 42 exists.

In this example, the service returns `503 Service Unavailable` for a temporary database outage. It reserves `404 Not Found` for a successful lookup that finds no matching record.

[Explore the banking API exercises →](https://github.com/AngelGota/java-banking-enginner)

</details>

</details>

<details>
<summary><strong>Kafka challenge</strong> · Prevent a duplicate credit</summary>


<img width="100%" src="./profile/kafka.svg" alt="A producer publishes PaymentPosted event 42 once. Kafka delivers it twice to the same consumer.">

The consumer credits an account, then crashes before committing its Kafka offset. When it restarts, event `#42` arrives again. **How would you prevent a second credit?**

<details>
<summary>A · Commit the offset before crediting the account</summary>

That closes one failure window but opens another. If the consumer crashes after committing the offset and before writing the credit, it can skip the payment on restart.

</details>

<details>
<summary>B · Save the event ID and the credit in one database transaction</summary>

**That's the approach I'd use here.** Insert the event ID into a table with a unique constraint. Apply the credit only if the insert succeeds. Commit both changes together, then commit the Kafka offset.

On replay, the database recognizes the event ID and the balance stays the same.

</details>

<details>
<summary>C · Use the account ID as the Kafka partition key</summary>

A stable partition key helps keep events for one account in order. The same partition can still deliver event `#42` twice.

</details>

</details>

<img width="100%" src="./profile/divider.svg" alt="">

### GitHub activity

<a href="https://github.com/AngelGota?tab=overview"><img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=AngelGota&theme=tokyonight" alt="Angelo's contribution history"></a>

<img width="100%" src="./profile/divider.svg" alt="">

<a href="https://www.linkedin.com/in/angelogota/"><img width="100%" src="./profile/lima.svg" alt="Connect with Angelo Gomez on LinkedIn · Lima, Peru"></a>
