# Dernys Méndez Montero

**Senior Full Stack Engineer · C# / .NET · Angular · TypeScript**

Based in Piracicaba, São Paulo, Brazil. Open to remote backend and full-stack roles.

I build enterprise applications and REST APIs. At SICMA21, I worked with C#, Angular, Entity Framework and SQL Server. On independent projects, I helped cut deployment time from about two hours to 15 minutes using Docker and CI/CD. As CTO at Datalisoft, I led the architecture of DLS Cosmos and mentored developers through code reviews.

## Featured project

### [Lead Management CRM](https://github.com/dernysbr/lead-management-crm)

A local portfolio demo for sales teams. An operator can assign a lead, change its status and track the pipeline. The API uses ASP.NET Core on .NET 10, PostgreSQL and Npgsql. The frontend uses React and TypeScript.

- **Duplicate submissions** — A unique constraint on normalized email addresses prevents two simultaneous requests from creating the same lead.
- **Concurrent edits** — The API checks the record version when updating a lead. A stale update returns HTTP 409 so an operator cannot silently overwrite a colleague’s changes.
- **Verification** — Run the stack with Docker Compose and use the smoke test to check capture, validation, duplicate handling and stale updates.

[API implementation](https://github.com/dernysbr/lead-management-crm/blob/main/api/Program.cs) · [Smoke test](https://github.com/dernysbr/lead-management-crm/blob/main/scripts/smoke.py) · [Setup and limitations](https://github.com/dernysbr/lead-management-crm#run-the-demo)

## Other work

- [MarIA OS](https://github.com/dernys/mariaos) — Multi-tenant ERP prototype for retail and hospitality, covering point of sale, inventory and purchasing.
- [KIRABIT](https://kirabitbr.lovable.app) — Business website and lead capture workflow.

## Contato · Contacto

**PT-BR** — Desenvolvo sistemas empresariais com .NET e Angular. Busco oportunidades remotas em desenvolvimento backend e full stack a partir do Brasil.

**ES** — Desarrollo aplicaciones empresariales y APIs con .NET y Angular. Estoy disponible para trabajar en remoto desde Brasil.

[LinkedIn](https://www.linkedin.com/in/dernys-mendez-montero-345470457/)
