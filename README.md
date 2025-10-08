# La Casa de Sabor - Bilingual Restaurant Website

## Project info

**URL**: https://lovable.dev/projects/2c3b8237-422c-404b-8724-036b23f52929

## 🌍 Dynamic Translation Setup

This website features **real-time translation** between Spanish and English using the Gemini API. The chatbot button controls the entire website language dynamically.

### Gemini API Configuration

1. **Get your Gemini API key** from: https://makersuite.google.com/app/apikey
2. **Create a `.env` file** in the project root:
   ```
   VITE_GEMINI_API_KEY=your_gemini_api_key_here
   ```
3. **Replace** `your_gemini_api_key_here` with your actual API key
4. **Restart the development server** after adding the API key

### Features

- ✅ **Spanish Default** - Website loads in Spanish
- ✅ **Dynamic Translation** - All content translates in real-time
- ✅ **Dashboard Integration** - User-generated content translates automatically
- ✅ **Gemini API** - Professional translation for dynamic content
- ✅ **Fallback System** - Static translations for common UI elements
- ✅ **PKR Pricing** - Maintained in both languages

## 🚀 Deployment

### Quick Deploy to Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/la-casa-de-sabor)

### Manual Deployment

1. **Fork this repository** on GitHub
2. **Connect to Vercel**:
   - Go to [Vercel Dashboard](https://vercel.com/dashboard)
   - Click "New Project"
   - Import your forked repository
3. **Set environment variables**:
   - `VITE_GEMINI_API_KEY`: Your Gemini API key
4. **Deploy** - Vercel will automatically build and deploy

### Local Development

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/la-casa-de-sabor.git
cd la-casa-de-sabor

# Install dependencies
npm install

# Create environment file
cp env.example .env
# Edit .env with your Gemini API key

# Start development server
npm run dev
```

For detailed deployment instructions, see [DEPLOYMENT.md](./DEPLOYMENT.md).

## How can I edit this code?

There are several ways of editing your application.

**Use Lovable**

Simply visit the [Lovable Project](https://lovable.dev/projects/2c3b8237-422c-404b-8724-036b23f52929) and start prompting.

Changes made via Lovable will be committed automatically to this repo.

**Use your preferred IDE**

If you want to work locally using your own IDE, you can clone this repo and push changes. Pushed changes will also be reflected in Lovable.

The only requirement is having Node.js & npm installed - [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

Follow these steps:

```sh
# Step 1: Clone the repository using the project's Git URL.
git clone <YOUR_GIT_URL>

# Step 2: Navigate to the project directory.
cd <YOUR_PROJECT_NAME>

# Step 3: Install the necessary dependencies.
npm i

# Step 4: Start the development server with auto-reloading and an instant preview.
npm run dev
```

**Edit a file directly in GitHub**

- Navigate to the desired file(s).
- Click the "Edit" button (pencil icon) at the top right of the file view.
- Make your changes and commit the changes.

**Use GitHub Codespaces**

- Navigate to the main page of your repository.
- Click on the "Code" button (green button) near the top right.
- Select the "Codespaces" tab.
- Click on "New codespace" to launch a new Codespace environment.
- Edit files directly within the Codespace and commit and push your changes once you're done.

## What technologies are used for this project?

This project is built with:

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS

## How can I deploy this project?

Simply open [Lovable](https://lovable.dev/projects/2c3b8237-422c-404b-8724-036b23f52929) and click on Share -> Publish.

## Can I connect a custom domain to my Lovable project?

Yes, you can!

To connect a domain, navigate to Project > Settings > Domains and click Connect Domain.

Read more here: [Setting up a custom domain](https://docs.lovable.dev/features/custom-domain#custom-domain)
