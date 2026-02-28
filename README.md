# Flask + Strapi Multipage CMS Website

A minimal, structured multipage CMS-driven website using Flask and Strapi v4.

## 🚀 Quick Start

### 1. Backend Setup (Flask)
```bash
# Install dependencies
pip install -r requirements.txt

# Run the application
python app.py
```
The site will be available at `http://127.0.0.1:5000`.

### 2. Strapi Configuration
Ensure Strapi is running on `http://localhost:1337`.

#### Create Single Type: `global-setting`
- **site_name**: Text
- **footer_text**: Text

#### Create Collection Type: `page`
- **title**: Text
- **slug**: UID (Attached to `title`)
- **raw_html**: Rich Text (or Text) (For the actual HTML body content)
- **raw_css**: Text (For specific component or page styles)
- **raw_js**: Text (For any javascript interactions)
- **seo_title**: Text
- **seo_description**: Text

#### Enable Public Permissions
1. Go to **Settings** > **Users & Permissions Plugin** > **Roles**.
2. Click on **Public**.
3. Under **Permissions**, find **Page**.
4. Check **find** and **findOne** (or similar depending on your Strapi version).
5. Click **Save**.

## 🎯 Testing

### Dynamic Navigation
1. Create multiple pages in Strapi (e.g., `About`, `Services`, `Blog`).
2. Refresh the Flask app at `http://127.0.0.1:5000`.
3. The navigation bar will automatically populated with links to all your Strapi pages.
4. Slug-based routing remains automatic for any page created.

### JavaScript Execution
In the Strapi `content` field, add the following to test JS execution:
```html
<button onclick="alert('JS Working')" class="bg-blue-500 text-white px-4 py-2 rounded">
  Test Button
</button>
<script>
  console.log("Page script executed from Strapi");
</script>
```

## 🔐 Security Note
This project uses the `|safe` filter in Jinja templates to render HTML and execute scripts fetched from Strapi. 
> [!WARNING]
> Only use `|safe` when the content source is trusted (like your own CMS). Rendering untrusted user-generated content with `|safe` can lead to XSS vulnerabilities.

## 🛠 Project Structure
- `app.py`: Main Flask routes and error handling.
- `services/strapi_client.py`: Service layer for fetching CMS data.
- `templates/`: Jinja2 templates (Base, Page, 404).
- `static/`: Static assets (CSS/JS).
- `.env`: Environment variables (Strapi URL).
