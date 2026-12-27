# CareerNEST

One web app where many organisations can sign up, add their employees, and post jobs those employees can apply for. Behind it are small Node.js services that get more copies when traffic grows.

A team project from late 2023, by [Debraj Dhar](https://github.com/Debraj550), [ras5014](https://github.com/ras5014) and [scharan005](https://github.com/scharan005).

![The welcome page](github_images/1.png)

| Employee home | Application dashboard |
|---|---|
| ![Employee home page](github_images/2.png) | ![Dashboard listing submitted job applications](github_images/3.png) |

## How it fits together

```
React app (3000)
   ├── Tenant service (8001)        organisations: sign-up and login
   ├── Onboarding service (8002)    employees: registration and login
   ├── Job posts service (8003)     post and list jobs
   └── Applications service (8004)  apply, and see your applications
                 │
             PostgreSQL

Master server (8080)   forwards requests, and adds copies of busy services
```

**Many organisations, one database.** Organisations share the same tables. Each employee and job carries a `tenant_id`, and the job list is filtered by it.

**Scaling.** The [master server](server/Master_Server/server.js) counts the requests it forwards to each service. Every 5 seconds it adds one copy of any service that has had more than 2 since the last increase, up to 10 copies, using Docker Swarm. The numbers are low on purpose, to make scaling easy to see. It only scales up.

The React app calls the services directly, so send requests to port 8080 to see the scaling work.

**Built with** React, TypeScript, Tailwind CSS, Node.js, Express, Knex, PostgreSQL, Docker Swarm

## What is finished

| Part | State |
|---|---|
| Organisation sign-up, employee registration and login, with hashed passwords | Works |
| Posting and listing jobs, applying, application dashboard | Works |
| Forwarding and automatic scaling | Works |
| Leave requests | A page only. The service has no logic yet |
| Discussion board, and choosing a load balancer per organisation | Not built |

This was a learning project, so do not use it with real data. The services trust the `tenant_id` they are sent and do not check who is asking.

## Run it

You need Docker, Node.js and a PostgreSQL database. The code has not changed since December 2023, so some packages may need updating.

The database tables are not included. Create `tenants`, `employeeRegister`, `employeedetails`, `job_details`, `job_applications` and `tenant_loadbalancer_mapping` to match the queries in each service's `controller` folder.

1. In each folder under `server/` except `Master_Server`, add a `.env` file:

   ```
   PORT=
   postgres_HOST=
   postgres_PORT=5432
   postgres_USER=
   postgres_PASSWORD=
   postgres_DATABASE=
   ```

   `PORT` is the service's own port: 8001 for tenants, 8002 for onboarding, 8003 for job posts and 8004 for applications. Leave requests are not part of the deployment, so that folder can be skipped.

   In `Employee_Onboarding_Service`, also set `DEFAULT_PASSWORD`. New employees get it as their first password.

2. Run `npm install` in `client` and in each of those folders, and in `Master_Server`. The containers use these folders directly, so the packages have to be there.

3. Build the images:

   ```bash
   docker build -t client_image ./client
   docker build -t tenant_service_image ./server/Tenant_management_Service
   docker build -t employee_onboarding_service_image ./server/Employee_Onboarding_Service
   docker build -t job_posts_service_image ./server/Job_posts_Service
   docker build -t job_application_service_image ./server/Job_applications_Service
   docker build -t master_load_balancer_image ./server/Master_Server
   ```

4. Start everything. The name must be `cloud_project`, because the master server looks for it:

   ```bash
   docker swarm init
   docker stack deploy -c docker-compose.yml cloud_project
   ```

5. Open http://localhost:3000.

To stop: `docker stack rm cloud_project`
