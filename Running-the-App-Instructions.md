# Ways to Run the App

## 1: Using Docker Containers

- First build the containers with the command `docker-compose up --build -d`
- When finished using the containers, close them with the command `docker-compose down`
- The frontend runs on "localhost:3000"
- The backend runs on "localhost:5001"

## 2: Running Manually

### Installation & Running Frontend

- cd frontend
- `npm install --legacy-peer-dep`
- Once in frontend directory, run `npm run dev`
- Note (Important): please use "--legacy-peer-dep" flag with npm install as shown above.

### Running Backend

- cd backend
- `npm install`
- Once in backend directory, run `node server.js`. Note: Won't reload by itself.
- Once in backend directory, run `npm start` for auto-reload.
- Node: you must .env file that has MONGO_URI=mongodb+srv://<username>:<password>@cluster0.p23io.mongodb.net/Money-Lens-MongoDB?retryWrites=true&w=majority
- Note: Replace `username` & `password` with actual credentials.

## 3: Running via CD

### Overview

The Docker image includes everything needed to run the application. However, instead of manually running the Docker container, we utilize a GitHub Actions CD pipeline that automates the process of building and deploying the image locally.

This pipeline requires:
    - Docker Desktop running
    - GitHub Actions self-hosted runner active on your machine 

### One-Time Setup for Local Testing (First-Time Users)

1. Start Docker Desktop on your machine.  
                                                                                                    
2. Go to your GitHub repository:
    - Click on Settings → Actions → Runners
    - Click on "New self-hosted runner" (top right corner)
    - Choose the appropriate OS and architecture for your machine    
                                                     
3. Open your terminal and run the commands provided under:
    - Download section (downloads the runner)
    - Configuration section (registers the runner)

4. Once done, your terminal should display: “Listening for Jobs”

### For Every New Session
Each time you want to use the CD pipeline locally:
- Navigate to the `actions-runner` directory in your terminal                                                                  
- Start the GitHub Actions runner:	
									
    Windows: `./run.cmd`

    Mac/Linux: `./run.sh`

Again, you should see: “Listening for Jobs”. 
Also, ensure Docker Desktop is running.

### How to Run the Docker Image via CD Pipeline

There are two ways to run the Docker image using the CD pipeline:
1. Manual Trigger
    - Go to your GitHub repository → Actions
    - Find the CD Pipeline workflow
    - Click on "Run workflow"
    - Select the `develop` branch and start the workflow

This will build the Docker image, push it to DockerHub, and deploy it locally on your system.

IMPORTANT: Docker Desktop and GitHub Runner must be running beforehand.

2. Auto Trigger via Code Changes
    - Create a new branch off develop
    - Push some changes (e.g., update a file)
    - Create a pull request and merge it into develop	
							
This merge will automatically trigger the CD pipeline, which:
- Builds the Docker image
- Pushes it to DockerHub
- Deploys the application locally

Again, make sure the GitHub runner and Docker Desktop are running before merging for this to succeed.

### Test the Deployment

Once deployed locally, visit:
🔗 http://localhost:3000/
This should show the running application.

### Need Help?

If you want to test the pipeline but don’t want to go through the setup, you can ask: 
Sahil Sharma
He can run Docker Desktop and the GitHub runner on his system. Once your pull request is merged into develop, the CD pipeline will run and update the Docker images accordingly.

# Two-Factor Authentication (2FA)

The app includes Two-Factor Authentication using Google Authenticator. All necessary dependencies are included in the package.json files and will be installed with `npm install`. To use 2FA:

1. Download Google Authenticator on your mobile device
2. During signup, you'll be prompted to scan a QR code with Google Authenticator
3. After scanning, enter the 6-digit code from Google Authenticator to complete setup
4. For future logins, you'll need to enter the current code from Google Authenticator

# Running Tests

See our ![test plan](https://github.com/Money-Lens/Money-Lens-App/blob/main/documentation/Money-Lens_Test-Plan.pdf) for more details.

## Unit and Integration:

- cd tests
- `npm install --save-dev jest supertest @jest/globals`
- `npx jest --coverage` to show coverage or `npx jest` for just test suite summary
- npm test

Run a specific test file

- cd tests/integration_tests
- npm test [filename]

Run test coverage

- npm run test:coverage

## Test Account for Sign ins

For Plaid account connection:

user: user_good

password: pass_good