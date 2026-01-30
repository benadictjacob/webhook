# GitHub Activity Tracker

## Setup

1.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

2.  **Start MongoDB**
    Ensure MongoDB is running locally on port 27017.

3.  **Run Application**
    ```bash
    python app.py
    ```

4.  **Expose via Ngrok**
    ```bash
    ngrok http 5000
    ```
    Copy the forwarding URL (e.g., `https://xxxx.ngrok-free.app`).

## GitHub Webhook Configuration

1.  Go to your repository Settings -> Webhooks -> Add webhook.
2.  **Payload URL**: `<NGROK_URL>/webhook`
3.  **Content type**: `application/json`
4.  **Select events**:
    - Just the `push` event
    - Let me select individual events -> Check `Pull requests`
5.  Add webhook.

## Usage

- Access `http://localhost:5000` to view the activity feed.
- The page updates every 15 seconds.
