## Overview

This project is a dynamic web application designed to automatically update its pages upon data insertion or modification in the database. 

The primary goal was to achieve real-time updates with using RDS like AWS Aurora, but I thought it would be enough to use DynamoDB so I don’t use RDS.

## Tech Stack

- **Frontend:** Vue 3 (Node.js 18)
- **Backend:** Spring Boot 3 (Java 17)
- **Database:** AWS DynamoDB
- **Serverless Processing:** AWS Lambda
- **Messaging Service:** AWS SQS

## Architecture

![Architecture of this project](https://github.com/wkghd1223/snow-city/blob/master/project-structure.png?raw=true)


The application architecture is designed to listen for changes in the database and trigger relevant updates on the frontend. The process flow is as follows:

1. **Data insertion**: Clicking page send data to Spring boot application through [Socket.io](http://socket.io/) module.
2. **Database Changes:** Any insertion or modification in DynamoDB triggers AWS Lambda functions.
3. **Event Stream Processing:** AWS Lambda processes these changes and forwards the required data to AWS SQS.
4. **Frontend Updates:** The backend listens to the SQS for updates, ensuring that page content reflects the latest database state. Send this message to frontend through [Socket.io](http://socket.io/).

## Deploy

### Frontend

1. Build the Vue project.
2. Upload the `/dist` folder to **AWS S3**.
3. Use **AWS CloudFront** to serve the project.
4. Link the DNS to the CDN using **AWS Route 53**.
5. Use **AWS Certificate Manager** to enable SSL termination.

### Backend

1. Build the Spring project using **Gradle**.
2. Upload the `.jar` file to the **EC2 server**.
3. Run the application using the `nohup` command.
4. Configure **Nginx** to perform port forwarding for specific DNS entries (`api.snow-city.world`, `socket.snow-city.world`).
5. Enable SSL termination with **Let’s Encrypt** and **Nginx**.

> 💡 I initially planned to deploy backend server as a serverless solution using Lambda, ACM, and related services. However, it turned out to be more challenging than I had anticipated. As a result, I decided to use EC2, Let’s Encrypt, and Nginx instead.
