# Simple Email Backend

This is a simple Express.js backend project to send emails from your portfolio contact form.

## Setup

1.  **Install Dependencies:**
    ```bash
    npm install
    ```

2.  **Configure Environment Variables:**
    Open the `.env` file and update the following:
    *   `EMAIL_USER`: Your email address (e.g., `your-email@gmail.com`).
    *   `EMAIL_PASS`: Your email password or App Password.
        *   **For Gmail:** You likely need to use an **App Password** if you have 2-Step Verification enabled. Go to your Google Account > Security > 2-Step Verification > App passwords.

3.  **Run the Server:**
    ```bash
    npm start
    ```
    The server will start on `http://localhost:5000`.

## API Endpoint

*   **URL:** `/send-email`
*   **Method:** `POST`
*   **Body (JSON):**
    ```json
    {
      "name": "John Doe",
      "email": "john@example.com",
      "message": "Hello, this is a message from my portfolio!"
    }
    ```

## Testing

Open `test.html` in your browser to test the contact form functionality.
