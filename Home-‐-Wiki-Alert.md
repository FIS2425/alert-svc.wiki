# Wiki for Alert Microservice 📧

### **Level of Completion**
- **Current Status:** Production-Ready - **Release 1.0.1** 🚀 
- **Key Features Implemented:**
  - Sending medical appointment alerts via email
  - Integration with Sendgrid for email delivery
  - Serverless architecture with Knative
  - Circuit Breaker pattern implemented using Opossum
- **Integration:**
  - With authorization microservice.

### **API Description**
- **Base URLs:**
  - Development: `http://localhost:3004/api/v1`
  - Production: `/api/v1`
- **Endpoints:**

  1. **POST /alert/alert-appointment**
     - **Description:** Send a medical appointment alert.
     - **Request Body:**
       ```json
       {
         "email": "string",
         "clinic": "string",
         "dateAppointment": "string",
         "doctorName": "string"
       }
       ```
     - **Responses:**
       - `200`: Email sent and scheduled successfully
       - `400`: Missing required fields
       - `500`: Internal server error
       - `503`: Email service temporarily unavailable

### **Justification and Evidence**
- **Why a Microservice?**
  - **Modularity:** Focuses exclusively on sending alerts, making it easier to maintain and decouple from other services.
  - **Scalability:** Can scale independently to handle high email volumes efficiently.
  - **Reliability:** Implements the Circuit Breaker pattern using Opossum to ensure service resilience and prevent cascading failures in case of email service issues.
- **Supporting Evidence:**
  - Serverless architecture with Knative enables efficient function execution without server management.
  - Sendgrid integration as an email service provider allows flexible email sending configuration.

### **Clockify Tracking**
- **Team Member Contributions:**
  - **Carlos Baquero Villena:** X hours logged.
  - **Aitor Rodríguez Dueñas:** X hours logged.

### **Demonstration Video**
- **Link:** [Insert a link to the video showing the microservice in action]

---
