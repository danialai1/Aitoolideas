<!DOCTYPE html>

<html lang=”en”>

<head>

    <meta charset=”UTF-8”>

    <meta name=”viewport” content=”width=device-width, initial-scale=1.0”>

    <title>AI Toolre – Create Websites with AI Prompts</title>

    <link rel=”stylesheet” href=https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css>

    <style>

        :root {

            --bg-primary: #0f172a;

            --bg-secondary: #1e293b;

            --bg-card: rgba(30, 41, 59, 0.7);

            --text-primary: #e2e8f0;

            --text-secondary: #94a3b8;

            --accent: #6366f1;

            --accent-hover: #4f46e5;

            --success: #10b981;

            --warning: #f59e0b;

            --danger: #ef4444;

            --glass: rgba(255, 255, 255, 0.05);

            --border: rgba(99, 102, 241, 0.3);

            --radius: 12px;

            --shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.5);

            --transition: all 0.3s ease;

        }



•	{

            Margin: 0;

            Padding: 0;

            Box-sizing: border-box;

            Font-family: ‘Inter’, -apple-system, BlinkMacSystemFont, ‘Segoe UI’, Roboto, Oxygen, Ubuntu, Cantarell, ‘Open Sans’, ‘Helvetica Neue’, sans-serif;

        }



        Body {

            Background: var(--bg-primary);

            Color: var(--text-primary);

            Line-height: 1.6;

            Overflow-x: hidden;

            Background-image: 

                Radial-gradient(at 10% 20%, rgba(99, 102, 241, 0.1) 0px, transparent 50%),

                Radial-gradient(at 90% 80%, rgba(139, 92, 246, 0.1) 0px, transparent 50%);

        }



        .container {

            Width: 100%;

            Max-width: 1200px;

            Margin: 0 auto;

            Padding: 0 1.5rem;

        }



        Section {

            Padding: 5rem 0;

        }



        .btn {

            Display: inline-block;

            Padding: 0.8rem 1.8rem;

            Background: var(--accent);

            Color: white;

            Border-radius: 50px;

            Font-weight: 600;

            Text-decoration: none;

            Transition: var(--transition);

            Border: none;

            Cursor: pointer;

            Font-size: 1rem;

            Box-shadow: var(--shadow);

        }



        .btn:hover {

            Background: var(--accent-hover);

            Transform: translateY(-3px);

            Box-shadow: 0 15px 30px -5px rgba(99, 102, 241, 0.3);

        }



        .btn-outline {

            Background: transparent;

            Border: 2px solid var(--accent);

            Color: var(--accent);

        }



        .btn-outline:hover {

            Background: var(--accent);

            Color: white;

        }



        .section-title {

            Text-align: center;

            Margin-bottom: 3rem;

        }



        .section-title h2 {

            Font-size: 2.5rem;

            Margin-bottom: 1rem;

            Background: linear-gradient(to right, var(--text-primary), var(--accent));

            -webkit-background-clip: text;

            -webkit-text-fill-color: transparent;

            Display: inline-block;

        }



        .section-title p {

            Color: var(--text-secondary);

            Max-width: 600px;

            Margin: 0 auto;

            Font-size: 1.1rem;

        }



        /* Header & Navigation */

        Header {

            Position: fixed;

            Top: 0;

            Left: 0;

            Width: 100%;

            z-index: 100;

            padding: 1.5rem 0;

            backdrop-filter: blur(10px);

            background: var(--glass);

            border-bottom: 1px solid var(--border);

        }



        .header-container {

            Display: flex;

            Justify-content: space-between;

            Align-items: center;

        }



        .logo {

            Font-size: 1.8rem;

            Font-weight: 700;

            Color: var(--text-primary);

            Display: flex;

            Align-items: center;

            Gap: 0.5rem;

            Text-decoration: none;

        }



        .logo span {

            Color: var(--accent);

        }



        .nav-links {

            Display: flex;

            Gap: 2rem;

            List-style: none;

        }



        .nav-links a {

            Color: var(--text-secondary);

            Text-decoration: none;

            Font-weight: 500;

            Transition: var(--transition);

            Position: relative;

        }



        .nav-links a:hover, .nav-links a.active {

            Color: var(--text-primary);

        }



        .nav-links a::after {

            Content: ‘’;

            Position: absolute;

            Bottom: -5px;

            Left: 0;

            Width: 0;

            Height: 2px;

            Background: var(--accent);

            Transition: var(--transition);

        }



        .nav-links a:hover::after, .nav-links a.active::after {

            Width: 100%;

        }



        .nav-buttons {

            Display: flex;

            Gap: 1rem;

            Align-items: center;

        }



        /* Hero Section */

        .hero {

            Padding-top: 10rem;

            Position: relative;

            Overflow: hidden;

        }



        .hero-content {

            Display: flex;

            Align-items: center;

            Gap: 3rem;

        }



        .hero-text {

            Flex: 1;

        }



        .hero-text h1 {

            Font-size: 3.5rem;

            Line-height: 1.2;

            Margin-bottom: 1.5rem;

        }



        .hero-text h1 span {

            Color: var(--accent);

        }



        .hero-text p {

            Font-size: 1.2rem;

            Color: var(--text-secondary);

            Margin-bottom: 2rem;

            Max-width: 600px;

        }



        .hero-actions {

            Display: flex;

            Gap: 1rem;

            Margin-top: 2rem;

        }



        .hero-image {

            Flex: 1;

            Position: relative;

        }



        .hero-image img {

            Max-width: 100%;

            Border-radius: var(--radius);

            Box-shadow: var(--shadow);

        }



        /* Prompt Generator */

        .prompt-generator {

            Background: var(--bg-card);

            Border: 1px solid var(--border);

            Border-radius: var(--radius);

            Padding: 2rem;

            Backdrop-filter: blur(10px);

            Box-shadow: var(--shadow);

            Margin-top: 3rem;

        }



        .generator-header {

            Display: flex;

            Justify-content: space-between;

            Align-items: center;

            Margin-bottom: 1.5rem;

        }



        .generator-header h3 {

            Font-size: 1.5rem;

            Display: flex;

            Align-items: center;

            Gap: 0.5rem;

        }



        .generator-steps {

            Display: flex;

            Gap: 1rem;

            Margin-bottom: 2rem;

        }



        .step {

            Flex: 1;

            Text-align: center;

            Padding: 1.5rem;

            Background: var(--bg-secondary);

            Border-radius: var(--radius);

            Border: 1px solid var(--border);

            Transition: var(--transition);

        }



        .step.active {

            Border-color: var(--accent);

            Box-shadow: 0 0 0 2px var(--accent);

        }



        .step-number {

            Width: 35px;

            Height: 35px;

            Background: var(--accent);

            Color: white;

            Border-radius: 50%;

            Display: flex;

            Align-items: center;

            Justify-content: center;

            Margin: 0 auto 1rem;

            Font-weight: bold;

        }



        .generator-body {

            Display: flex;

            Gap: 2rem;

        }



        .input-section {

            Flex: 1;

        }



        .form-group {

            Margin-bottom: 1.5rem;

        }



        .form-group label {

            Display: block;

            Margin-bottom: 0.5rem;

            Font-weight: 500;

        }



        Select, input, textarea {

            Width: 100%;

            Padding: 0.9rem 1.2rem;

            Background: var(--bg-secondary);

            Border: 1px solid var(--border);

            Border-radius: var(--radius);

            Color: var(--text-primary);

            Font-size: 1rem;

            Transition: var(--transition);

        }



        Select:focus, input:focus, textarea:focus {

            Outline: none;

            Border-color: var(--accent);

            Box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.2);

        }



        .feature-chips {

            Display: flex;

            Flex-wrap: wrap;

            Gap: 0.8rem;

            Margin-top: 0.5rem;

        }



        .feature-chip {

            Background: var(--bg-secondary);

            Padding: 0.6rem 1.2rem;

            Border-radius: 50px;

            Cursor: pointer;

            Transition: var(--transition);

            Border: 1px solid var(--border);

            Font-size: 0.9rem;

            Display: flex;

            Align-items: center;

            Gap: 0.5rem;

        }



        .feature-chip:hover {

            Border-color: var(--accent);

        }



        .feature-chip.active {

            Background: var(--accent);

            Border-color: var(--accent);

        }



        .output-section {

            Flex: 1;

            Display: flex;

            Flex-direction: column;

            Gap: 1.5rem;

        }



        .prompt-display {

            Background: var(--bg-secondary);

            Border-radius: var(--radius);

            Padding: 1.5rem;

            Border: 1px solid var(--border);

            Height: 250px;

            Overflow-y: auto;

        }



        .prompt-display pre {

            White-space: pre-wrap;

            Font-family: ‘Fira Code’, monospace;

            Font-size: 0.9rem;

            Line-height: 1.6;

            Color: var(--text-primary);

        }



        .preview-section {

            Background: var(--bg-secondary);

            Border-radius: var(--radius);

            Padding: 1.5rem;

            Border: 1px solid var(--border);

            Height: 250px;

            Display: flex;

            Align-items: center;

            Justify-content: center;

            Color: var(--text-secondary);

        }



        .output-actions {

            Display: flex;

            Gap: 1rem;

            Justify-content: center;

        }



        /* Features Section */

        .features {

            Background: linear-gradient(to bottom, var(--bg-primary), rgba(15, 23, 42, 0.8));

        }



        .features-grid {

            Display: grid;

            Grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));

            Gap: 2rem;

        }



        .feature-card {

            Background: var(--bg-card);

            Border: 1px solid var(--border);

            Border-radius: var(--radius);

            Padding: 2rem;

            Transition: var(--transition);

            Backdrop-filter: blur(10px);

        }



        .feature-card:hover {

            Transform: translateY(-10px);

            Box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.5);

        }



        .feature-icon {

            Width: 70px;

            Height: 70px;

            Background: rgba(99, 102, 241, 0.1);

            Border-radius: 50%;

            Display: flex;

            Align-items: center;

            Justify-content: center;

            Margin-bottom: 1.5rem;

            Color: var(--accent);

            Font-size: 1.8rem;

        }



        .feature-card h3 {

            Font-size: 1.4rem;

            Margin-bottom: 1rem;

        }



        .feature-card p {

            Color: var(--text-secondary);

        }



        /* Prompt Examples Section */

        .prompt-examples {

            Background: var(--bg-secondary);

            Padding: 5rem 0;

            Border-top: 1px solid var(--border);

            Border-bottom: 1px solid var(--border);

        }

        

        .prompt-tabs {

            Background: var(--bg-card);

            Border: 1px solid var(--border);

            Border-radius: var(--radius);

            Overflow: hidden;

            Margin-top: 2rem;

            Box-shadow: var(--shadow);

        }

        

        .tab-buttons {

            Display: flex;

            Background: var(--bg-secondary);

            Border-bottom: 1px solid var(--border);

            Overflow-x: auto;

            Padding: 0 1rem;

        }

        

        .tab-buttons::-webkit-scrollbar {

            Height: 6px;

        }

        

        .tab-buttons::-webkit-scrollbar-thumb {

            Background: var(--accent);

            Border-radius: 10px;

        }

        

        .tab-btn {

            Padding: 1rem 1.5rem;

            Background: transparent;

            Border: none;

            Color: var(--text-secondary);

            Font-weight: 600;

            Cursor: pointer;

            Position: relative;

            Transition: var(--transition);

            White-space: nowrap;

            Display: flex;

            Align-items: center;

            Gap: 0.5rem;

        }

        

        .tab-btn.active {

            Color: var(--accent);

        }

        

        .tab-btn.active::after {

            Content: ‘’;

            Position: absolute;

            Bottom: -1px;

            Left: 0;

            Width: 100%;

            Height: 3px;

            Background: var(--accent);

        }

        

        .tab-btn:hover:not(.active) {

            Background: rgba(255, 255, 255, 0.03);

        }

        

        .tab-content {

            Padding: 2rem;

            Display: none;

        }

        

        .tab-content.active {

            Display: block;

        }

        

        .prompt-example-card {

            Background: var(--bg-secondary);

            Border-radius: var(--radius);

            Padding: 1.5rem;

            Border: 1px solid var(--border);

            Margin-bottom: 1.5rem;

        }

        

        .prompt-example-card h3 {

            Font-size: 1.3rem;

            Margin-bottom: 0.5rem;

            Display: flex;

            Align-items: center;

            Gap: 0.5rem;

        }

        

        .prompt-meta {

            Display: flex;

            Flex-wrap: wrap;

            Gap: 1.5rem;

            Margin-bottom: 1rem;

            Font-size: 0.85rem;

            Color: var(--text-secondary);

        }

        

        .meta-item {

            Display: flex;

            Align-items: center;

            Gap: 0.3rem;

        }

        

        .prompt-description {

            Margin-bottom: 1rem;

            Color: var(--text-secondary);

            Line-height: 1.6;

        }

        

        .prompt-example-card pre {

            Background: var(--bg-primary);

            Padding: 1.5rem;

            Border-radius: var(--radius);

            Overflow-x: auto;

            Margin-bottom: 1.5rem;

            Font-family: ‘Fira Code’, monospace;

            Font-size: 0.9rem;

            Line-height: 1.6;

            Border: 1px solid var(--border);

        }

        

        .prompt-actions {

            Display: flex;

            Gap: 1rem;

        }

        

        .prompt-library-cta {

            Text-align: center;

            Margin-top: 3rem;

            Padding: 2.5rem;

            Background: var(--bg-card);

            Border-radius: var(--radius);

            Border: 1px solid var(--border);

            Display: flex;

            Flex-direction: column;

            Gap: 2rem;

        }

        

        .cta-content h3 {

            Font-size: 1.5rem;

            Margin-bottom: 0.5rem;

        }

        

        .cta-content p {

            Color: var(--text-secondary);

            Margin-bottom: 1.5rem;

            Max-width: 600px;

            Margin-left: auto;

            Margin-right: auto;

        }

        

        .cta-buttons {

            Display: flex;

            Gap: 1rem;

            Justify-content: center;

        }

        

        .cta-stats {

            Display: flex;

            Justify-content: center;

            Gap: 3rem;

        }

        

        .stat-item {

            Text-align: center;

        }

        

        .stat-number {

            Font-size: 2rem;

            Font-weight: 700;

            Color: var(--accent);

            Margin-bottom: 0.3rem;

        }

        

        .stat-label {

            Font-size: 0.9rem;

            Color: var(--text-secondary);

        }



        /* Testimonials */

        .testimonials-container {

            Max-width: 800px;

            Margin: 0 auto;

        }



        .testimonial {

            Background: var(--bg-card);

            Border: 1px solid var(--border);

            Border-radius: var(--radius);

            Padding: 2.5rem;

            Margin: 2rem 0;

            Position: relative;

            Backdrop-filter: blur(10px);

        }



        .testimonial:before {

            Content: ‘”’;

            Position: absolute;

            Top: 1rem;

            Left: 1.5rem;

            Font-size: 5rem;

            Color: var(--accent);

            Opacity: 0.2;

            Font-family: serif;

            Line-height: 1;

        }



        .testimonial-content {

            Font-size: 1.1rem;

            Font-style: italic;

            Margin-bottom: 1.5rem;

            Position: relative;

            z-index: 1;

        }



        .testimonial-author {

            Display: flex;

            Align-items: center;

            Gap: 1rem;

        }



        .author-avatar {

            Width: 50px;

            Height: 50px;

            Border-radius: 50%;

            Background: var(--accent);

            Display: flex;

            Align-items: center;

            Justify-content: center;

            Color: white;

            Font-weight: bold;

        }



        .author-info h4 {

            Font-size: 1.1rem;

            Margin-bottom: 0.2rem;

        }



        .author-info p {

            Color: var(--text-secondary);

            Font-size: 0.9rem;

        }



        /* Footer */

        Footer {

            Background: var(--bg-secondary);

            Padding: 4rem 0 0;

            Border-top: 1px solid var(--border);

        }



        .footer-grid {

            Display: grid;

            Grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));

            Gap: 2.5rem;

            Margin-bottom: 3rem;

        }



        .footer-column h3 {

            Font-size: 1.3rem;

            Margin-bottom: 1.5rem;

            Position: relative;

            Padding-bottom: 0.8rem;

        }



        .footer-column h3::after {

            Content: ‘’;

            Position: absolute;

            Bottom: 0;

            Left: 0;

            Width: 50px;

            Height: 2px;

            Background: var(--accent);

        }



        .footer-links {

            List-style: none;

        }



        .footer-links li {

            Margin-bottom: 0.8rem;

        }



        .footer-links a {

            Color: var(--text-secondary);

            Text-decoration: none;

            Transition: var(--transition);

            Display: flex;

            Align-items: center;

            Gap: 0.5rem;

        }



        .footer-links a:hover {

            Color: var(--accent);

            Transform: translateX(5px);

        }



        .contact-info {

            Margin: 1.5rem 0;

        }

        

        .footer-email {

            Color: var(--text-secondar
