CREATE THE PROJECT:
 Make a Node.js app (simple Express server).
 Add a Dockerfile to containerize the app.
 Push your code to a GitHub repo.
CONTAINERIZE WITH DOCKER:
 Dockerfile defines how your app runs in a container.
CONFIGURE GITHUB SECRETS: 
 Since the pipeline needs to push to DockerHub, you must store your DockerHub credentials securely.
 Go to GitHub → Repo → Settings → Secrets and Variables → Actions
 Add:
 DOCKER_USERNAME → your DockerHub username
 DOCKER_PASSWORD → your DockerHub password or access token
WRITE GITHUB ACTIONS WORKFLOW
 The workflow file tells GitHub what to do on each push.
 Create folder: .github/workflows/ 
Push to github rep and deploy the app. 
