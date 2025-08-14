# H<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JUGAAD AI Marketplace - Powered by SUMAN Enterprises</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --amazon-dark: #131921;
            --amazon-light: #232f3e;
            --amazon-yellow: #febd69;
            --amazon-orange: #f3a847;
            --amazon-gray: #eaeded;
            --amazon-text: #0f1111;
            --amazon-price: #b12704;
            --modal-bg: rgba(0, 0, 0, 0.8);
            --ai-primary: #4e54c8;
            --ai-secondary: #8f94fb;
            --success-green: #067d62;
            --warning-orange: #ff9900;
            --error-red: #d13212;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: var(--amazon-gray);
            color: var(--amazon-text);
            line-height: 1.6;
            overflow-x: hidden;
        }
        
        /* Header Styles */
        header {
            background-color: var(--amazon-dark);
            color: white;
            padding: 10px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.3);
        }
        
        .logo-container {
            display: flex;
            align-items: center;
            cursor: pointer;
            transition: transform 0.3s;
        }
        
        .logo-container:hover {
            transform: scale(1.05);
        }
        
        .logo-icon {
            font-size: 28px;
            color: var(--ai-primary);
            margin-right: 10px;
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.7; }
        }
        
        .logo-text {
            display: flex;
            flex-direction: column;
        }
        
        .logo-text h1 {
            font-size: 22px;
            font-weight: 700;
            letter-spacing: -0.5px;
            background: linear-gradient(45deg, var(--ai-primary), var(--ai-secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        
        .powered-by {
            font-size: 12px;
            color: #cccccc;
        }
        
        .search-container {
            display: flex;
            flex-grow: 1;
            max-width: 700px;
            margin: 0 20px;
            position: relative;
        }
        
        .search-select {
            background-color: #f3f3f3;
            border: none;
            border-radius: 4px 0 0 4px;
            padding: 0 10px;
            border-right: 1px solid #ddd;
            font-size: 14px;
            cursor: pointer;
            min-width: 120px;
            outline: none;
        }
        
        .search-input {
            flex-grow: 1;
            padding: 12px;
            border: none;
            font-size: 16px;
            outline: none;
        }
        
        .search-input:focus {
            box-shadow: inset 0 0 0 2px var(--ai-primary);
        }
        
        .search-button {
            background-color: var(--amazon-orange);
            border: none;
            border-radius: 0 4px 4px 0;
            padding: 0 20px;
            cursor: pointer;
            transition: all 0.3s;
            color: var(--amazon-dark);
            font-size: 16px;
        }
        
        .search-button:hover {
            background-color: var(--amazon-yellow);
            transform: scale(1.05);
        }
        
        .search-results {
            position: absolute;
            top: 100%;
            left: 0;
            right: 0;
            background: white;
            border-radius: 0 0 4px 4px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
            z-index: 100;
            display: none;
            max-height: 300px;
            overflow-y: auto;
        }
        
        .search-item {
            padding: 12px 15px;
            border-bottom: 1px solid #eee;
            cursor: pointer;
            transition: background 0.2s;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .search-item:hover {
            background: #f5f5f5;
        }
        
        .search-item:last-child {
            border-bottom: none;
        }
        
        .header-actions {
            display: flex;
            gap: 15px;
            align-items: center;
        }
        
        .header-action {
            color: white;
            text-decoration: none;
            display: flex;
            flex-direction: column;
            align-items: center;
            font-size: 13px;
            padding: 5px 8px;
            cursor: pointer;
            transition: all 0.3s;
            border-radius: 4px;
            position: relative;
        }
        
        .header-action:hover {
            background-color: rgba(255,255,255,0.1);
            color: var(--amazon-yellow);
            transform: translateY(-2px);
        }
        
        .cart-count {
            position: absolute;
            top: -5px;
            right: -5px;
            background: var(--amazon-price);
            color: white;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 11px;
            font-weight: bold;
            animation: bounce 0.5s ease;
        }
        
        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% { transform: translateY(0); }
            40% { transform: translateY(-5px); }
            60% { transform: translateY(-3px); }
        }
        
        /* Navigation Bar */
        .nav-bar {
            background-color: var(--amazon-light);
            padding: 8px 20px;
            display: flex;
            gap: 20px;
            align-items: center;
            overflow-x: auto;
        }
        
        .nav-item {
            color: white;
            text-decoration: none;
            padding: 8px 12px;
            border-radius: 4px;
            transition: all 0.3s;
            white-space: nowrap;
            font-size: 14px;
            position: relative;
        }
        
        .nav-item:hover, .nav-item.active {
            background-color: rgba(255,255,255,0.1);
            transform: translateY(-1px);
        }
        
        .nav-item.active::after {
            content: '';
            position: absolute;
            bottom: -8px;
            left: 50%;
            transform: translateX(-50%);
            width: 0;
            height: 0;
            border-left: 5px solid transparent;
            border-right: 5px solid transparent;
            border-bottom: 5px solid var(--amazon-gray);
        }
        
        /* Main Content */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        
        /* Hero Section */
        .hero-section {
            background: linear-gradient(135deg, var(--ai-primary), var(--ai-secondary));
            color: white;
            padding: 40px 20px;
            text-align: center;
            margin-bottom: 30px;
            border-radius: 12px;
            position: relative;
            overflow: hidden;
        }
        
        .hero-section::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><circle cx="20" cy="20" r="2" fill="rgba(255,255,255,0.1)"/><circle cx="80" cy="40" r="1.5" fill="rgba(255,255,255,0.1)"/><circle cx="40" cy="80" r="1" fill="rgba(255,255,255,0.1)"/></svg>');
            animation: float 20s infinite linear;
        }
        
        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
            100% { transform: translateY(0px); }
        }
        
        .hero-content {
            position: relative;
            z-index: 1;
        }
        
        .hero-title {
            font-size: 2.5rem;
            margin-bottom: 15px;
            font-weight: 700;
        }
        
        .hero-subtitle {
            font-size: 1.2rem;
            margin-bottom: 25px;
            opacity: 0.9;
        }
        
        .cta-button {
            background: white;
            color: var(--ai-primary);
            padding: 12px 30px;
            border: none;
            border-radius: 25px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            text-decoration: none;
            display: inline-block;
        }
        
        .cta-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }
        
        /* Categories Section */
        .categories-section {
            margin-bottom: 40px;
        }
        
        .section-title {
            font-size: 1.8rem;
            margin-bottom: 20px;
            color: var(--amazon-text);
            font-weight: 600;
        }
        
        .categories-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .category-card {
            background: white;
            border-radius: 12px;
            padding: 20px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s;
            border: 2px solid transparent;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        
        .category-card:hover {
            transform: translateY(-5px);
            border-color: var(--ai-primary);
            box-shadow: 0 5px 20px rgba(0,0,0,0.15);
        }
        
        .category-icon {
            font-size: 2.5rem;
            margin-bottom: 15px;
            color: var(--ai-primary);
        }
        
        .category-name {
            font-size: 1.1rem;
            font-weight: 600;
            margin-bottom: 8px;
        }
        
        .category-count {
            color: #666;
            font-size: 0.9rem;
        }
        
        /* Products Section */
        .products-section {
            margin-bottom: 40px;
        }
        
        .products-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            flex-wrap: wrap;
            gap: 15px;
        }
        
        .filter-sort {
            display: flex;
            gap: 15px;
            align-items: center;
            flex-wrap: wrap;
        }
        
        .filter-select, .sort-select {
            padding: 8px 12px;
            border: 1px solid #ddd;
            border-radius: 4px;
            background: white;
            cursor: pointer;
            outline: none;
            transition: border-color 0.3s;
        }
        
        .filter-select:focus, .sort-select:focus {
            border-color: var(--ai-primary);
        }
        
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 20px;
        }
        
        .product-card {
            background: white;
            border-radius: 12px;
            overflow: hidden;
            cursor: pointer;
            transition: all 0.3s;
            border: 1px solid #e0e0e0;
            position: relative;
        }
        
        .product-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(0,0,0,0.15);
        }
        
        .product-image {
            height: 200px;
            background: linear-gradient(45deg, #f0f0f0, #e0e0e0);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
            color: var(--ai-primary);
            position: relative;
        }
        
        .product-badge {
            position: absolute;
            top: 10px;
            left: 10px;
            background: var(--success-green);
            color: white;
            padding: 4px 8px;
            border-radius: 4px;
            font-size: 0.8rem;
            font-weight: 600;
        }
        
        .product-badge.new { background: var(--ai-primary); }
        .product-badge.popular { background: var(--warning-orange); }
        .product-badge.premium { background: var(--amazon-price); }
        
        .product-info {
            padding: 15px;
        }
        
        .product-title {
            font-size: 1.1rem;
            font-weight: 600;
            margin-bottom: 8px;
            color: var(--amazon-text);
            line-height: 1.4;
        }
        
        .product-description {
            color: #666;
            font-size: 0.9rem;
            margin-bottom: 12px;
            line-height: 1.4;
        }
        
        .product-rating {
            display: flex;
            align-items: center;
            gap: 5px;
            margin-bottom: 10px;
        }
        
        .stars {
            color: var(--amazon-orange);
        }
        
        .rating-count {
            color: #666;
            font-size: 0.9rem;
        }
        
        .product-price {
            font-size: 1.3rem;
            font-weight: 700;
            color: var(--amazon-price);
            margin-bottom: 15px;
        }
        
        .product-actions {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
        }
        
        .btn-primary {
            background: var(--ai-primary);
            color: white;
            border: none;
            padding: 8px 12px;
            border-radius: 6px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s;
            flex: 1;
            font-size: 0.9rem;
            min-width: 90px;
        }
        
        .btn-primary:hover {
            background: var(--ai-secondary);
            transform: translateY(-1px);
        }
        
        .btn-secondary {
            background: white;
            color: var(--ai-primary);
            border: 2px solid var(--ai-primary);
            padding: 6px 12px;
            border-radius: 6px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s;
            font-size: 0.9rem;
            min-width: 80px;
        }
        
        .btn-secondary:hover {
            background: var(--ai-primary);
            color: white;
        }
        
        .buy-now-btn {
            background: var(--warning-orange) !important;
            color: white !important;
            border: 2px solid var(--warning-orange) !important;
        }
        
        .buy-now-btn:hover {
            background: #e68900 !important;
            border-color: #e68900 !important;
            color: white !important;
        }
        
        /* Modal Styles */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: var(--modal-bg);
            z-index: 2000;
            animation: fadeIn 0.3s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        .modal-content {
            background: white;
            margin: 5% auto;
            padding: 0;
            border-radius: 12px;
            max-width: 600px;
            max-height: 80vh;
            overflow-y: auto;
            position: relative;
            animation: slideIn 0.3s ease;
        }
        
        @keyframes slideIn {
            from { transform: translateY(-50px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        
        .modal-header {
            padding: 20px;
            border-bottom: 1px solid #eee;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: linear-gradient(45deg, var(--ai-primary), var(--ai-secondary));
            color: white;
            border-radius: 12px 12px 0 0;
        }
        
        .modal-title {
            font-size: 1.5rem;
            font-weight: 600;
        }
        
        .close-btn {
            background: rgba(255,255,255,0.2);
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: white;
            padding: 5px 10px;
            border-radius: 4px;
            transition: all 0.3s;
        }
        
        .close-btn:hover {
            background: rgba(255,255,255,0.3);
            transform: scale(1.1);
        }
        
        .modal-body {
            padding: 20px;
        }
        
        /* Cart Styles */
        .cart-item {
            display: flex;
            align-items: center;
            gap: 15px;
            padding: 15px 0;
            border-bottom: 1px solid #eee;
        }
        
        .cart-item:last-child {
            border-bottom: none;
        }
        
        .cart-item-image {
            width: 60px;
            height: 60px;
            background: linear-gradient(45deg, #f0f0f0, #e0e0e0);
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            color: var(--ai-primary);
        }
        
        .cart-item-info {
            flex: 1;
        }
        
        .cart-item-title {
            font-weight: 600;
            margin-bottom: 5px;
        }
        
        .cart-item-price {
            color: var(--amazon-price);
            font-weight: 600;
        }
        
        .quantity-controls {
            display: flex;
            align-items: center;
            gap: 10px;
            margin: 10px 0;
        }
        
        .quantity-btn {
            background: var(--ai-primary);
            color: white;
            border: none;
            width: 30px;
            height: 30px;
            border-radius: 4px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
        }
        
        .quantity-btn:hover {
            background: var(--ai-secondary);
            transform: scale(1.1);
        }
        
        .quantity-display {
            font-weight: 600;
            min-width: 30px;
            text-align: center;
        }
        
        .remove-btn {
            background: var(--amazon-price);
            color: white;
            border: none;
            padding: 5px 10px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 0.9rem;
            transition: all 0.3s;
        }
        
        .remove-btn:hover {
            background: var(--error-red);
            transform: scale(1.05);
        }
        
        .cart-total {
            text-align: right;
            padding: 20px 0;
            border-top: 2px solid #eee;
            margin-top: 20px;
        }
        
        .total-amount {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--amazon-price);
        }
        
        .checkout-btn {
            background: var(--warning-orange);
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 6px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            margin-top: 15px;
            width: 100%;
            transition: all 0.3s;
        }
        
        .checkout-btn:hover {
            background: #e68900;
            transform: translateY(-1px);
        }
        
        .checkout-btn:disabled {
            background: #ccc;
            cursor: not-allowed;
            transform: none;
        }
        
        /* Empty Cart */
        .empty-cart {
            text-align: center;
            padding: 40px;
            color: #666;
        }
        
        .empty-cart i {
            font-size: 4rem;
            margin-bottom: 20px;
            color: #ddd;
        }
        
        /* Footer */
        footer {
            background-color: var(--amazon-dark);
            color: white;
            padding: 40px 20px 20px;
            margin-top: 50px;
        }
        
        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
        }
        
        .footer-section h3 {
            margin-bottom: 15px;
            color: var(--amazon-yellow);
        }
        
        .footer-section ul {
            list-style: none;
        }
        
        .footer-section ul li {
            margin-bottom: 8px;
        }
        
        .footer-section ul li a {
            color: #ccc;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-section ul li a:hover {
            color: var(--amazon-yellow);
        }
        
        .footer-bottom {
            text-align: center;
            margin-top: 30px;
            padding-top: 20px;
            border-top: 1px solid #333;
            color: #ccc;
        }
        
        /* Success/Error Messages */
        .message {
            position: fixed;
            top: 80px;
            right: 20px;
            padding: 15px 20px;
            border-radius: 6px;
            color: white;
            font-weight: 600;
            z-index: 3000;
            display: none;
            align-items: center;
            gap: 10px;
            min-width: 300px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.2);
        }
        
        .message.success {
            background: var(--success-green);
        }
        
        .message.error {
            background: var(--error-red);
        }
        
        .message.show {
            display: flex;
            animation: slideInRight 0.3s ease;
        }
        
        @keyframes slideInRight {
            from { transform: translateX(100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }
        
        /* Loading Spinner */
        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid #f3f3f3;
            border-top: 3px solid var(--ai-primary);
            border-radius: 50%;
            animation: spin 1s linear infinite;
        }
        
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        .hidden {
            display: none !important;
        }
        
        /* Chatbot Styles */
        .chatbot-toggle {
            position: fixed;
            bottom: 20px;
            right: 20px;
            width: 60px;
            height: 60px;
            background: linear-gradient(45deg, var(--ai-primary), var(--ai-secondary));
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            box-shadow: 0 4px 20px rgba(78, 84, 200, 0.3);
            z-index: 1500;
            transition: all 0.3s ease;
            color: white;
            font-size: 1.5rem;
        }
        
        .chatbot-toggle:hover {
            transform: scale(1.1);
            box-shadow: 0 6px 25px rgba(78, 84, 200, 0.4);
        }
        
        .chat-notification {
            position: absolute;
            top: -5px;
            right: -5px;
            background: var(--amazon-price);
            color: white;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.8rem;
            font-weight: bold;
            animation: pulse 2s infinite;
        }
        
        .chatbot-container {
            position: fixed;
            bottom: 90px;
            right: 20px;
            width: 380px;
            height: 500px;
            background: white;
            border-radius: 15px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
            z-index: 1600;
            display: none;
            flex-direction: column;
            overflow: hidden;
            animation: slideInUp 0.3s ease;
        }
        
        @keyframes slideInUp {
            from {
                transform: translateY(20px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }
        
        .chatbot-header {
            background: linear-gradient(45deg, var(--ai-primary), var(--ai-secondary));
            color: white;
            padding: 15px;
            display: flex;
            align-items: center;
            gap: 12px;
            cursor: pointer;
            user-select: none;
        }
        
        .chatbot-avatar {
            width: 40px;
            height: 40px;
            background: rgba(255,255,255,0.2);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
        }
        
        .chatbot-info {
            flex: 1;
        }
        
        .chatbot-info h4 {
            margin: 0;
            font-size: 1.1rem;
            font-weight: 600;
        }
        
        .chatbot-status {
            font-size: 0.8rem;
            opacity: 0.9;
            display: flex;
            align-items: center;
            gap: 5px;
        }
        
        .chatbot-status::before {
            content: '';
            width: 8px;
            height: 8px;
            background: #4ade80;
            border-radius: 50%;
            animation: pulse 2s infinite;
        }
        
        .chatbot-controls {
            display: flex;
            gap: 5px;
        }
        
        .chatbot-minimize {
            background: rgba(255,255,255,0.2);
            border: none;
            color: white;
            width: 30px;
            height: 30px;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
        }
        
        .chatbot-minimize:hover {
            background: rgba(255,255,255,0.3);
        }
        
        .chatbot-body {
            flex: 1;
            display: flex;
            flex-direction: column;
            height: calc(100% - 70px);
        }
        
        .chatbot-messages {
            flex: 1;
            padding: 15px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 15px;
            max-height: 320px;
        }
        
        .chatbot-messages::-webkit-scrollbar {
            width: 6px;
        }
        
        .chatbot-messages::-webkit-scrollbar-track {
            background: #f1f1f1;
            border-radius: 3px;
        }
        
        .chatbot-messages::-webkit-scrollbar-thumb {
            background: var(--ai-primary);
            border-radius: 3px;
        }
        
        .bot-message, .user-message {
            display: flex;
            gap: 10px;
            animation: fadeInUp 0.3s ease;
        }
        
        @keyframes fadeInUp {
            from {
                transform: translateY(10px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }
        
        .user-message {
            flex-direction: row-reverse;
        }
        
        .message-avatar {
            width: 32px;
            height: 32px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.9rem;
            flex-shrink: 0;
        }
        
        .bot-message .message-avatar {
            background: linear-gradient(45deg, var(--ai-primary), var(--ai-secondary));
            color: white;
        }
        
        .user-message .message-avatar {
            background: var(--amazon-gray);
            color: var(--amazon-text);
        }
        
        .message-content {
            max-width: 80%;
            padding: 12px 15px;
            border-radius: 18px;
            position: relative;
            word-wrap: break-word;
        }
        
        .bot-message .message-content {
            background: #f8f9fa;
            color: var(--amazon-text);
            border-bottom-left-radius: 6px;
        }
        
        .user-message .message-content {
            background: linear-gradient(45deg, var(--ai-primary), var(--ai-secondary));
            color: white;
            border-bottom-right-radius: 6px;
        }
        
        .message-content p {
            margin: 0 0 8px 0;
            line-height: 1.4;
        }
        
        .message-content p:last-child {
            margin-bottom: 0;
        }
        
        .message-content ul {
            margin: 8px 0;
            padding-left: 20px;
        }
        
        .message-content li {
            margin-bottom: 4px;
        }
        
        .message-actions {
            display: flex;
            gap: 8px;
            margin-top: 8px;
            flex-wrap: wrap;
        }
        
        .action-btn {
            background: var(--ai-primary);
            color: white;
            border: none;
            padding: 6px 12px;
            border-radius: 15px;
            font-size: 0.8rem;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .action-btn:hover {
            background: var(--ai-secondary);
            transform: translateY(-1px);
        }
        
        .chatbot-input-area {
            border-top: 1px solid #e0e0e0;
            padding: 15px;
            background: #fafafa;
        }
        
        .language-selector {
            margin-bottom: 10px;
        }
        
        .language-selector select {
            width: 100%;
            padding: 8px 12px;
            border: 1px solid #ddd;
            border-radius: 8px;
            background: white;
            font-size: 0.9rem;
            cursor: pointer;
            outline: none;
        }
        
        .language-selector select:focus {
            border-color: var(--ai-primary);
        }
        
        .input-controls {
            display: flex;
            gap: 10px;
            margin-bottom: 10px;
        }
        
        .input-wrapper {
            flex: 1;
            position: relative;
            display: flex;
            align-items: center;
            background: white;
            border: 1px solid #ddd;
            border-radius: 25px;
            overflow: hidden;
        }
        
        .input-wrapper:focus-within {
            border-color: var(--ai-primary);
            box-shadow: 0 0 0 2px rgba(78, 84, 200, 0.1);
        }
        
        #chatInput {
            flex: 1;
            border: none;
            padding: 12px 15px;
            outline: none;
            font-size: 0.9rem;
            background: transparent;
        }
        
        .voice-input-btn {
            background: none;
            border: none;
            color: var(--ai-primary);
            padding: 8px 12px;
            cursor: pointer;
            transition: all 0.3s;
            border-radius: 50%;
        }
        
        .voice-input-btn:hover {
            background: rgba(78, 84, 200, 0.1);
        }
        
        .voice-input-btn.recording {
            color: var(--amazon-price);
            animation: pulse 1s infinite;
        }
        
        .send-btn {
            background: linear-gradient(45deg, var(--ai-primary), var(--ai-secondary));
            color: white;
            border: none;
            width: 45px;
            height: 45px;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
            flex-shrink: 0;
        }
        
        .send-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 4px 15px rgba(78, 84, 200, 0.3);
        }
        
        .send-btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: none;
        }
        
        .voice-controls {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .voice-toggle {
            background: none;
            border: 1px solid var(--ai-primary);
            color: var(--ai-primary);
            padding: 6px 12px;
            border-radius: 15px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 5px;
            font-size: 0.8rem;
            transition: all 0.3s;
        }
        
        .voice-toggle:hover {
            background: var(--ai-primary);
            color: white;
        }
        
        .voice-toggle.disabled {
            border-color: #ccc;
            color: #ccc;
        }
        
        .voice-toggle.disabled:hover {
            background: none;
            color: #ccc;
        }
        
        .typing-indicator {
            display: flex;
            align-items: center;
            gap: 5px;
            color: var(--ai-primary);
            font-size: 0.8rem;
        }
        
        .typing-indicator span {
            width: 6px;
            height: 6px;
            background: var(--ai-primary);
            border-radius: 50%;
            animation: typing 1.4s infinite ease-in-out;
        }
        
        .typing-indicator span:nth-child(1) { animation-delay: -0.32s; }
        .typing-indicator span:nth-child(2) { animation-delay: -0.16s; }
        .typing-indicator span:nth-child(3) { animation-delay: 0s; }
        
        @keyframes typing {
            0%, 80%, 100% {
                transform: scale(0.8);
                opacity: 0.5;
            }
            40% {
                transform: scale(1);
                opacity: 1;
            }
        }
        
        .message-timestamp {
            font-size: 0.7rem;
            opacity: 0.6;
            margin-top: 4px;
        }
        
        .voice-message {
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 8px 0;
        }
        
        .voice-play-btn {
            background: var(--ai-primary);
            color: white;
            border: none;
            width: 30px;
            height: 30px;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.8rem;
        }
        
        .voice-waveform {
            flex: 1;
            height: 20px;
            background: linear-gradient(90deg, var(--ai-primary), var(--ai-secondary));
            border-radius: 10px;
            position: relative;
            overflow: hidden;
        }
        
        .voice-waveform::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            height: 100%;
            width: 30%;
            background: rgba(255,255,255,0.3);
            animation: waveform 2s infinite;
        }
        
        @keyframes waveform {
            0% { transform: translateX(-100%); }
            100% { transform: translateX(400%); }
        }
        
        /* Responsive Design for Chatbot */
        @media (max-width: 768px) {
            .chatbot-container {
                width: calc(100vw - 40px);
                height: 70vh;
                bottom: 80px;
                right: 20px;
                left: 20px;
            }
            
            .chatbot-toggle {
                bottom: 15px;
                right: 15px;
            }
        }
        
        /* No Results */
        .no-results {
            text-align: center;
            padding: 60px 20px;
            color: #666;
        }
        
        .no-results i {
            font-size: 4rem;
            margin-bottom: 20px;
            color: #ddd;
        }
        
        .no-results h3 {
            margin-bottom: 10px;
            font-size: 1.5rem;
        }
        
        /* Responsive Design */
        @media (max-width: 768px) {
            header {
                flex-direction: column;
                gap: 10px;
                padding: 15px;
            }
            
            .search-container {
                margin: 0;
                max-width: 100%;
            }
            
            .header-actions {
                justify-content: center;
            }
            
            .nav-bar {
                padding: 8px 15px;
                gap: 10px;
            }
            
            .hero-title {
                font-size: 2rem;
            }
            
            .hero-subtitle {
                font-size: 1rem;
            }
            
            .container {
                padding: 15px;
            }
            
            .products-header {
                flex-direction: column;
                gap: 15px;
                align-items: stretch;
            }
            
            .filter-sort {
                justify-content: space-between;
            }
            
            .modal-content {
                margin: 10% 15px;
                max-width: none;
            }
            
            .message {
                right: 10px;
                left: 10px;
                min-width: auto;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="logo-container" onclick="location.reload()">
            <i class="fas fa-robot logo-icon"></i>
            <div class="logo-text">
                <h1>JUGAAD AI</h1>
                <span class="powered-by">Powered by SUMAN Enterprises</span>
            </div>
        </div>
        
        <div class="search-container">
            <select class="search-select" id="searchCategory">
                <option value="all">All Categories</option>
                <option value="electrical">Electrical</option>
                <option value="electronics">Electronics</option>
                <option value="machines">Machines</option>
                <option value="home">Home Products</option>
                <option value="industrial">Industrial</option>
            </select>
            <input type="text" class="search-input" id="searchInput" placeholder="Search electrical, electronics, machines, home & industrial products...">
            <button class="search-button" onclick="performSearch()" type="button">
                <i class="fas fa-search"></i>
            </button>
            <div class="search-results" id="searchResults"></div>
        </div>
        
        <div class="header-actions">
            <a href="#" class="header-action" onclick="showAccount()">
                <i class="fas fa-user"></i>
                <span>Account</span>
            </a>
            <a href="#" class="header-action" onclick="showOrders()">
                <i class="fas fa-box"></i>
                <span>Orders</span>
            </a>
            <a href="#" class="header-action" onclick="showCart()">
                <i class="fas fa-shopping-cart"></i>
                <span>Cart</span>
                <span class="cart-count" id="cartCount">0</span>
            </a>
        </div>
    </header>
    
    <!-- Navigation Bar -->
    <nav class="nav-bar">
        <a href="#" class="nav-item active" onclick="showHome(this)">
            <i class="fas fa-home"></i> Home
        </a>
        <a href="#" class="nav-item" onclick="showAllProducts(this)">
            <i class="fas fa-cube"></i> All Products
        </a>
        <a href="#" class="nav-item" onclick="showServices(this)">
            <i class="fas fa-cogs"></i> Services
        </a>
        <a href="#" class="nav-item" onclick="showAbout(this)">
            <i class="fas fa-info-circle"></i> About
        </a>
        <a href="#" class="nav-item" onclick="showCareer(this)">
            <i class="fas fa-briefcase"></i> Career
        </a>
        <a href="#" class="nav-item" onclick="showVendorRegistration(this)">
            <i class="fas fa-user-plus"></i> Vendor Registration
        </a>
    </nav>
    
    <!-- Main Content -->
    <div class="container">
        <!-- Hero Section -->
        <section class="hero-section">
            <div class="hero-content">
                <h2 class="hero-title">Welcome to JUGAAD Marketplace</h2>
                <p class="hero-subtitle">Discover premium electrical, electronics, machines, home & industrial products for all your needs</p>
                <button class="cta-button" onclick="scrollToProducts()" type="button">Explore Products</button>
            </div>
        </section>
        
        <!-- Categories Section -->
        <section class="categories-section">
            <h2 class="section-title">Popular Product Categories</h2>
            <div class="categories-grid">
                <div class="category-card" onclick="showCategory('electrical')">
                    <div class="category-icon">💡</div>
                    <div class="category-name">Electrical Products</div>
                    <div class="category-count">5+ products</div>
                </div>
                <div class="category-card" onclick="showCategory('electronics')">
                    <div class="category-icon">🔧</div>
                    <div class="category-name">Electronics</div>
                    <div class="category-count">5+ products</div>
                </div>
                <div class="category-card" onclick="showCategory('machines')">
                    <div class="category-icon">⚙️</div>
                    <div class="category-name">Machines</div>
                    <div class="category-count">5+ products</div>
                </div>
                <div class="category-card" onclick="showCategory('home')">
                    <div class="category-icon">🏠</div>
                    <div class="category-name">Home Products</div>
                    <div class="category-count">5+ products</div>
                </div>
                <div class="category-card" onclick="showCategory('industrial')">
                    <div class="category-icon">🏭</div>
                    <div class="category-name">Industrial</div>
                    <div class="category-count">10+ products</div>
                </div>
            </div>
        </section>
        
        <!-- Products Section -->
        <section class="products-section" id="products">
            <div class="products-header">
                <h2 class="section-title">Featured Products</h2>
                <div class="filter-sort">
                    <select class="filter-select" id="priceFilter" onchange="filterProducts()">
                        <option value="all">All Prices</option>
                        <option value="free">Free</option>
                        <option value="under100">Under $100</option>
                        <option value="under500">Under $500</option>
                        <option value="premium">Premium ($500+)</option>
                    </select>
                    <select class="sort-select" id="sortBy" onchange="sortProducts()">
                        <option value="featured">Featured</option>
                        <option value="price-low">Price: Low to High</option>
                        <option value="price-high">Price: High to Low</option>
                        <option value="rating">Highest Rated</option>
                        <option value="newest">Newest</option>
                    </select>
                </div>
            </div>
            
            <div class="products-grid" id="productsGrid">
                <!-- Products will be dynamically loaded here -->
            </div>
        </section>
    </div>
    
    <!-- Modal for Product Details -->
    <div class="modal" id="productModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 class="modal-title" id="modalTitle">Product Details</h3>
                <button class="close-btn" onclick="closeModal('productModal')" type="button">&times;</button>
            </div>
            <div class="modal-body" id="modalBody">
                <!-- Product details will be loaded here -->
            </div>
        </div>
    </div>
    
    <!-- Modal for Cart -->
    <div class="modal" id="cartModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 class="modal-title">Shopping Cart</h3>
                <button class="close-btn" onclick="closeModal('cartModal')" type="button">&times;</button>
            </div>
            <div class="modal-body">
                <div id="cartItems">
                    <!-- Cart items will be loaded here -->
                </div>
                <div class="cart-total">
                    <div class="total-amount">Total: $<span id="cartTotal">0.00</span></div>
                    <button class="checkout-btn" onclick="checkout()" id="checkoutBtn" type="button">Proceed to Checkout</button>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Modal for Account -->
    <div class="modal" id="accountModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 class="modal-title">My Account</h3>
                <button class="close-btn" onclick="closeModal('accountModal')" type="button">&times;</button>
            </div>
            <div class="modal-body">
                <div style="text-align: center; padding: 20px;">
                    <i class="fas fa-user-circle" style="font-size: 4rem; color: var(--ai-primary); margin-bottom: 20px;"></i>
                    <h3>Welcome to JUGAAD AI</h3>
                    <p style="margin: 15px 0; color: #666;">Manage your AI solutions and preferences</p>
                    <div style="display: grid; gap: 10px; margin-top: 20px;">
                        <button class="btn-primary" onclick="showMessage('Profile management coming soon!', 'success')" type="button">My Profile</button>
                        <button class="btn-primary" onclick="showMessage('Subscription management coming soon!', 'success')" type="button">Subscriptions</button>
                        <button class="btn-primary" onclick="showMessage('API key management coming soon!', 'success')" type="button">API Keys</button>
                        <button class="btn-primary" onclick="showMessage('Settings coming soon!', 'success')" type="button">Settings</button>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Modal for Orders -->
    <div class="modal" id="ordersModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 class="modal-title">My Orders</h3>
                <button class="close-btn" onclick="closeModal('ordersModal')" type="button">&times;</button>
            </div>
            <div class="modal-body">
                <div style="text-align: center; padding: 20px;">
                    <i class="fas fa-box-open" style="font-size: 4rem; color: var(--ai-primary); margin-bottom: 20px;"></i>
                    <h3>Order History</h3>
                    <p style="margin: 15px 0; color: #666;">Track your AI solution purchases and subscriptions</p>
                    <div style="margin-top: 20px;">
                        <p style="color: #999;">No orders yet. Start exploring our AI solutions!</p>
                        <button class="btn-primary" onclick="closeModal('ordersModal'); scrollToProducts()" style="margin-top: 15px;" type="button">Browse Products</button>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Modal for About -->
    <div class="modal" id="aboutModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 class="modal-title">About JUGAAD AI</h3>
                <button class="close-btn" onclick="closeModal('aboutModal')" type="button">&times;</button>
            </div>
            <div class="modal-body">
                <div style="padding: 20px;">
                    <div style="text-align: center; margin-bottom: 30px;">
                        <i class="fas fa-robot" style="font-size: 4rem; color: var(--ai-primary); margin-bottom: 20px;"></i>
                        <h2 style="color: var(--ai-primary); margin-bottom: 15px;">Revolutionizing AI Solutions</h2>
                    </div>
                    
                    <div style="margin-bottom: 25px;">
                        <h4 style="color: var(--ai-primary); margin-bottom: 10px;">Our Mission</h4>
                        <p style="line-height: 1.6; color: #666;">At JUGAAD AI, we democratize artificial intelligence by making cutting-edge AI tools and solutions accessible to businesses of all sizes. We bridge the gap between complex AI technology and practical business applications.</p>
                    </div>
                    
                    <div style="margin-bottom: 25px;">
                        <h4 style="color: var(--ai-primary); margin-bottom: 10px;">Why Choose Us?</h4>
                        <div style="display: grid; gap: 15px;">
                            <div style="display: flex; align-items: center; gap: 10px;">
                                <i class="fas fa-check-circle" style="color: var(--success-green);"></i>
                                <span>Curated AI solutions from leading providers</span>
                            </div>
                            <div style="display: flex; align-items: center; gap: 10px;">
                                <i class="fas fa-check-circle" style="color: var(--success-green);"></i>
                                <span>Expert consultation and implementation support</span>
                            </div>
                            <div style="display: flex; align-items: center; gap: 10px;">
                                <i class="fas fa-check-circle" style="color: var(--success-green);"></i>
                                <span>Scalable solutions for startups to enterprises</span>
                            </div>
                            <div style="display: flex; align-items: center; gap: 10px;">
                                <i class="fas fa-check-circle" style="color: var(--success-green);"></i>
                                <span>24/7 technical support and maintenance</span>
                            </div>
                        </div>
                    </div>
                    
                    <div style="background: linear-gradient(45deg, var(--ai-primary), var(--ai-secondary)); color: white; padding: 20px; border-radius: 10px; text-align: center;">
                        <h4 style="margin-bottom: 10px;">Powered by SUMAN Enterprises</h4>
                        <p style="margin: 0; opacity: 0.9;">Trusted technology partner since 2020</p>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Modal for Career -->
    <div class="modal" id="careerModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 class="modal-title">Career Opportunities</h3>
                <button class="close-btn" onclick="closeModal('careerModal')" type="button">&times;</button>
            </div>
            <div class="modal-body">
                <div style="padding: 20px;">
                    <div style="text-align: center; margin-bottom: 30px;">
                        <i class="fas fa-rocket" style="font-size: 4rem; color: var(--ai-primary); margin-bottom: 20px;"></i>
                        <h2 style="color: var(--ai-primary); margin-bottom: 15px;">Join the AI Revolution</h2>
                        <p style="color: #666;">Be part of a team that's shaping the future of artificial intelligence</p>
                    </div>
                    
                    <div style="margin-bottom: 25px;">
                        <h4 style="color: var(--ai-primary); margin-bottom: 15px;">Open Positions</h4>
                        <div style="display: grid; gap: 15px;">
                            <div style="border: 1px solid #e0e0e0; border-radius: 8px; padding: 15px;">
                                <h5 style="margin-bottom: 8px; color: var(--amazon-text);">AI Solutions Architect</h5>
                                <p style="color: #666; font-size: 0.9rem; margin-bottom: 10px;">Design and implement AI solutions for enterprise clients</p>
                                <div style="display: flex; gap: 10px; font-size: 0.8rem; color: #999;">
                                    <span><i class="fas fa-map-marker-alt"></i> Remote/Hybrid</span>
                                    <span><i class="fas fa-clock"></i> Full-time</span>
                                    <span><i class="fas fa-dollar-sign"></i> Competitive</span>
                                </div>
                            </div>
                            
                            <div style="border: 1px solid #e0e0e0; border-radius: 8px; padding: 15px;">
                                <h5 style="margin-bottom: 8px; color: var(--amazon-text);">Machine Learning Engineer</h5>
                                <p style="color: #666; font-size: 0.9rem; margin-bottom: 10px;">Develop and deploy ML models for various AI applications</p>
                                <div style="display: flex; gap: 10px; font-size: 0.8rem; color: #999;">
                                    <span><i class="fas fa-map-marker-alt"></i> Remote/Hybrid</span>
                                    <span><i class="fas fa-clock"></i> Full-time</span>
                                    <span><i class="fas fa-dollar-sign"></i> Competitive</span>
                                </div>
                            </div>
                            
                            <div style="border: 1px solid #e0e0e0; border-radius: 8px; padding: 15px;">
                                <h5 style="margin-bottom: 8px; color: var(--amazon-text);">AI Product Manager</h5>
                                <p style="color: #666; font-size: 0.9rem; margin-bottom: 10px;">Lead product strategy for AI marketplace platform</p>
                                <div style="display: flex; gap: 10px; font-size: 0.8rem; color: #999;">
                                    <span><i class="fas fa-map-marker-alt"></i> Remote/Hybrid</span>
                                    <span><i class="fas fa-clock"></i> Full-time</span>
                                    <span><i class="fas fa-dollar-sign"></i> Competitive</span>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <div style="background: #f8f9fa; padding: 20px; border-radius: 10px; margin-bottom: 20px;">
                        <h4 style="color: var(--ai-primary); margin-bottom: 15px;">Why Work With Us?</h4>
                        <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px;">
                            <div style="text-align: center;">
                                <i class="fas fa-brain" style="font-size: 2rem; color: var(--ai-primary); margin-bottom: 10px;"></i>
                                <h6>Cutting-edge Technology</h6>
                                <p style="font-size: 0.9rem; color: #666;">Work with latest AI technologies</p>
                            </div>
                            <div style="text-align: center;">
                                <i class="fas fa-users" style="font-size: 2rem; color: var(--ai-primary); margin-bottom: 10px;"></i>
                                <h6>Collaborative Team</h6>
                                <p style="font-size: 0.9rem; color: #666;">Join a diverse, talented team</p>
                            </div>
                            <div style="text-align: center;">
                                <i class="fas fa-chart-line" style="font-size: 2rem; color: var(--ai-primary); margin-bottom: 10px;"></i>
                                <h6>Growth Opportunities</h6>
                                <p style="font-size: 0.9rem; color: #666;">Advance your career with us</p>
                            </div>
                        </div>
                    </div>
                    
                    <div style="text-align: center;">
                        <button class="btn-primary" onclick="showMessage('Application portal coming soon! Send your resume to careers@jugaadai.com', 'success')" style="padding: 12px 30px; font-size: 1.1rem;" type="button">
                            <i class="fas fa-paper-plane"></i> Apply Now
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Modal for Support -->
    <div class="modal" id="supportModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 class="modal-title" id="supportModalTitle">Support</h3>
                <button class="close-btn" onclick="closeModal('supportModal')" type="button">&times;</button>
            </div>
            <div class="modal-body" id="supportModalBody">
                <!-- Support content will be loaded here -->
            </div>
        </div>
    </div>
    
    <!-- Modal for Vendor Registration -->
    <div class="modal" id="vendorModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 class="modal-title">Vendor Registration</h3>
                <button class="close-btn" onclick="closeModal('vendorModal')" type="button">&times;</button>
            </div>
            <div class="modal-body">
                <div style="padding: 20px;">
                    <div style="text-align: center; margin-bottom: 30px;">
                        <i class="fas fa-handshake" style="font-size: 4rem; color: var(--ai-primary); margin-bottom: 20px;"></i>
                        <h2 style="color: var(--ai-primary); margin-bottom: 15px;">Partner With Us</h2>
                        <p style="color: #666;">Join our marketplace and reach thousands of AI enthusiasts</p>
                    </div>
                    
                    <div style="margin-bottom: 25px;">
                        <h4 style="color: var(--ai-primary); margin-bottom: 15px;">Vendor Benefits</h4>
                        <div style="display: grid; gap: 12px;">
                            <div style="display: flex; align-items: center; gap: 10px; padding: 10px; background: #f8f9fa; border-radius: 6px;">
                                <i class="fas fa-globe" style="color: var(--success-green);"></i>
                                <span>Global marketplace reach</span>
                            </div>
                            <div style="display: flex; align-items: center; gap: 10px; padding: 10px; background: #f8f9fa; border-radius: 6px;">
                                <i class="fas fa-chart-bar" style="color: var(--success-green);"></i>
                                <span>Advanced analytics and insights</span>
                            </div>
                            <div style="display: flex; align-items: center; gap: 10px; padding: 10px; background: #f8f9fa; border-radius: 6px;">
                                <i class="fas fa-credit-card" style="color: var(--success-green);"></i>
                                <span>Secure payment processing</span>
                            </div>
                            <div style="display: flex; align-items: center; gap: 10px; padding: 10px; background: #f8f9fa; border-radius: 6px;">
                                <i class="fas fa-headset" style="color: var(--success-green);"></i>
                                <span>24/7 vendor support</span>
                            </div>
                            <div style="display: flex; align-items: center; gap: 10px; padding: 10px; background: #f8f9fa; border-radius: 6px;">
                                <i class="fas fa-bullhorn" style="color: var(--success-green);"></i>
                                <span>Marketing and promotional support</span>
                            </div>
                        </div>
                    </div>
                    
                    <div style="background: linear-gradient(45deg, var(--ai-primary), var(--ai-secondary)); color: white; padding: 20px; border-radius: 10px; margin-bottom: 25px;">
                        <h4 style="margin-bottom: 15px; text-align: center;">Registration Process</h4>
                        <div style="display: grid; gap: 15px;">
                            <div style="display: flex; align-items: center; gap: 15px;">
                                <div style="background: rgba(255,255,255,0.2); border-radius: 50%; width: 30px; height: 30px; display: flex; align-items: center; justify-content: center; font-weight: bold;">1</div>
                                <span>Submit application with company details</span>
                            </div>
                            <div style="display: flex; align-items: center; gap: 15px;">
                                <div style="background: rgba(255,255,255,0.2); border-radius: 50%; width: 30px; height: 30px; display: flex; align-items: center; justify-content: center; font-weight: bold;">2</div>
                                <span>Verification and approval process (2-3 days)</span>
                            </div>
                            <div style="display: flex; align-items: center; gap: 15px;">
                                <div style="background: rgba(255,255,255,0.2); border-radius: 50%; width: 30px; height: 30px; display: flex; align-items: center; justify-content: center; font-weight: bold;">3</div>
                                <span>Setup your vendor dashboard</span>
                            </div>
                            <div style="display: flex; align-items: center; gap: 15px;">
                                <div style="background: rgba(255,255,255,0.2); border-radius: 50%; width: 30px; height: 30px; display: flex; align-items: center; justify-content: center; font-weight: bold;">4</div>
                                <span>Start listing your AI products</span>
                            </div>
                        </div>
                    </div>
                    
                    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; margin-bottom: 25px;">
                        <div style="text-align: center; padding: 15px; border: 1px solid #e0e0e0; border-radius: 8px;">
                            <i class="fas fa-percentage" style="font-size: 2rem; color: var(--ai-primary); margin-bottom: 10px;"></i>
                            <h6>Low Commission</h6>
                            <p style="font-size: 0.9rem; color: #666;">Only 5% platform fee</p>
                        </div>
                        <div style="text-align: center; padding: 15px; border: 1px solid #e0e0e0; border-radius: 8px;">
                            <i class="fas fa-clock" style="font-size: 2rem; color: var(--ai-primary); margin-bottom: 10px;"></i>
                            <h6>Quick Setup</h6>
                            <p style="font-size: 0.9rem; color: #666;">Go live in 24 hours</p>
                        </div>
                        <div style="text-align: center; padding: 15px; border: 1px solid #e0e0e0; border-radius: 8px;">
                            <i class="fas fa-shield-alt" style="font-size: 2rem; color: var(--ai-primary); margin-bottom: 10px;"></i>
                            <h6>Secure Platform</h6>
                            <p style="font-size: 0.9rem; color: #666;">Enterprise-grade security</p>
                        </div>
                    </div>
                    
                    <div style="text-align: center;">
                        <button class="btn-primary" onclick="showMessage('Vendor registration portal coming soon! Contact us at vendors@jugaadai.com', 'success')" style="padding: 12px 30px; font-size: 1.1rem; margin-right: 10px;">
                            <i class="fas fa-user-plus"></i> Register as Vendor
                        </button>
                        <button class="btn-secondary" onclick="showMessage('Vendor guide will be sent to your email!', 'success')" style="padding: 12px 30px; font-size: 1.1rem;">
                            <i class="fas fa-download"></i> Download Guide
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- AI Chatbot -->
    <div class="chatbot-container" id="chatbotContainer">
        <div class="chatbot-header" onclick="toggleChatbot()">
            <div class="chatbot-avatar">
                <i class="fas fa-robot"></i>
            </div>
            <div class="chatbot-info">
                <h4>JUGAAD AI Assistant</h4>
                <span class="chatbot-status" id="chatbotStatus">Online • Ready to help</span>
            </div>
            <div class="chatbot-controls">
                <button class="chatbot-minimize" onclick="toggleChatbot()" title="Minimize chat">
                    <i class="fas fa-minus"></i>
                </button>
            </div>
        </div>
        
        <div class="chatbot-body" id="chatbotBody">
            <div class="chatbot-messages" id="chatbotMessages">
                <div class="bot-message">
                    <div class="message-avatar">
                        <i class="fas fa-robot"></i>
                    </div>
                    <div class="message-content">
                        <p>Hello! I'm your JUGAAD AI Assistant. I can help you with:</p>
                        <ul>
                            <li>🛍️ Product recommendations</li>
                            <li>🔧 Technical support</li>
                            <li>📦 Order assistance</li>
                            <li>🌍 Multiple languages</li>
                            <li>🔊 Voice responses</li>
                        </ul>
                        <p>How can I assist you today?</p>
                    </div>
                </div>
            </div>
            
            <div class="chatbot-input-area">
                <div class="language-selector">
                    <select id="chatLanguage" onchange="changeLanguage()">
                        <option value="en">🇺🇸 English</option>
                        <option value="es">🇪🇸 Español</option>
                        <option value="fr">🇫🇷 Français</option>
                        <option value="de">🇩🇪 Deutsch</option>
                        <option value="it">🇮🇹 Italiano</option>
                        <option value="pt">🇵🇹 Português</option>
                        <option value="ru">🇷🇺 Русский</option>
                        <option value="zh">🇨🇳 中文</option>
                        <option value="ja">🇯🇵 日本語</option>
                        <option value="ko">🇰🇷 한국어</option>
                        <option value="ar">🇸🇦 العربية</option>
                        <option value="hi">🇮🇳 हिंदी</option>
                    </select>
                </div>
                
                <div class="input-controls">
                    <div class="input-wrapper">
                        <input type="text" id="chatInput" placeholder="Type your message..." onkeypress="handleChatKeyPress(event)">
                        <button class="voice-input-btn" id="voiceInputBtn" onclick="toggleVoiceInput()" title="Voice input">
                            <i class="fas fa-microphone"></i>
                        </button>
                    </div>
                    <button class="send-btn" onclick="sendMessage()" title="Send message">
                        <i class="fas fa-paper-plane"></i>
                    </button>
                </div>
                
                <div class="voice-controls">
                    <button class="voice-toggle" id="voiceToggle" onclick="toggleVoiceResponse()" title="Toggle voice responses">
                        <i class="fas fa-volume-up"></i>
                        <span>Voice ON</span>
                    </button>
                    <div class="typing-indicator" id="typingIndicator" style="display: none;">
                        <span></span>
                        <span></span>
                        <span></span>
                        AI is typing...
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Chatbot Toggle Button -->
    <div class="chatbot-toggle" id="chatbotToggle" onclick="openChatbot()">
        <i class="fas fa-comments"></i>
        <div class="chat-notification" id="chatNotification">1</div>
    </div>

    <!-- Success/Error Message -->
    <div class="message" id="messageBox">
        <i class="fas fa-check-circle"></i>
        <span id="messageText">Success!</span>
    </div>
    
    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-section">
                <h3>About JUGAAD AI</h3>
                <ul>
                    <li><a href="#" onclick="showAbout()">Our Story</a></li>
                    <li><a href="#" onclick="showAbout()">Mission & Vision</a></li>
                    <li><a href="#" onclick="showAbout()">AI Ethics</a></li>
                    <li><a href="#" onclick="showCareer()">Careers</a></li>
                </ul>
            </div>
            <div class="footer-section">
                <h3>Product Categories</h3>
                <ul>
                    <li><a href="#" onclick="showCategory('electrical')">Electrical Products</a></li>
                    <li><a href="#" onclick="showCategory('electronics')">Electronics</a></li>
                    <li><a href="#" onclick="showCategory('machines')">Machines</a></li>
                    <li><a href="#" onclick="showCategory('home')">Home Products</a></li>
                    <li><a href="#" onclick="showCategory('industrial')">Industrial</a></li>
                </ul>
            </div>
            <div class="footer-section">
                <h3>Support</h3>
                <ul>
                    <li><a href="#" onclick="showSupportModal('help')">Help Center</a></li>
                    <li><a href="#" onclick="showSupportModal('docs')">Documentation</a></li>
                    <li><a href="#" onclick="showSupportModal('api')">API Reference</a></li>
                    <li><a href="#" onclick="showSupportModal('contact')">Contact Us</a></li>
                </ul>
            </div>
            <div class="footer-section">
                <h3>Connect</h3>
                <ul>
                    <li><a href="#" onclick="showMessage('Social media links coming soon!', 'success')"><i class="fab fa-twitter"></i> Twitter</a></li>
                    <li><a href="#" onclick="showMessage('LinkedIn page coming soon!', 'success')"><i class="fab fa-linkedin"></i> LinkedIn</a></li>
                    <li><a href="#" onclick="showMessage('GitHub repository coming soon!', 'success')"><i class="fab fa-github"></i> GitHub</a></li>
                    <li><a href="#" onclick="showMessage('YouTube channel coming soon!', 'success')"><i class="fab fa-youtube"></i> YouTube</a></li>
                </ul>
            </div>
        </div>
        <div class="footer-bottom">
            <p>&copy; 2024 JUGAAD AI Marketplace - Powered by SUMAN Enterprises. All rights reserved.</p>
        </div>
    </footer>
    
    <script>
        // Comprehensive product data across multiple categories
        const products = [
            // Electrical Products
            {
                id: 1,
                title: "Smart LED Panel Light - 48W Ultra Bright",
                description: "Energy-efficient LED panel with smart controls, dimming features, and long-lasting performance for offices and homes.",
                price: 89.99,
                category: "electrical",
                rating: 4.8,
                reviews: 2156,
                badge: "Best Seller",
                icon: "💡",
                features: ["Smart Controls", "Dimming Function", "Energy Efficient", "Long Lifespan", "Easy Installation", "Warranty 5 Years"]
            },
            {
                id: 2,
                title: "Industrial Circuit Breaker - 100A Triple Phase",
                description: "Heavy-duty circuit breaker for industrial applications with overload protection and safety features.",
                price: 299.99,
                category: "electrical",
                rating: 4.9,
                reviews: 1543,
                badge: "Industrial Grade",
                icon: "⚡",
                features: ["100A Capacity", "Triple Phase", "Overload Protection", "Arc Fault Detection", "Remote Monitoring", "UL Listed"]
            },
            {
                id: 3,
                title: "Smart Home Electrical Panel - WiFi Enabled",
                description: "Modern electrical distribution panel with smart monitoring, mobile app control, and energy usage tracking.",
                price: 599.99,
                category: "electrical",
                rating: 4.7,
                reviews: 987,
                badge: "Smart Home",
                icon: "🏠",
                features: ["WiFi Connectivity", "Mobile App Control", "Energy Monitoring", "Safety Alerts", "Remote Access", "Cloud Analytics"]
            },
            {
                id: 4,
                title: "High-Voltage Power Transformer - 500KVA",
                description: "Industrial-grade power transformer for heavy electrical loads with excellent efficiency and reliability.",
                price: 12999.99,
                category: "electrical",
                rating: 4.8,
                reviews: 234,
                badge: "Heavy Duty",
                icon: "🔌",
                features: ["500KVA Capacity", "High Efficiency", "Oil Cooled", "Overload Protection", "Low Maintenance", "10 Year Warranty"]
            },
            {
                id: 5,
                title: "Solar Inverter System - 10KW Grid Tie",
                description: "Advanced solar power inverter with grid-tie capability, MPPT technology, and monitoring system.",
                price: 2499.99,
                category: "electrical",
                rating: 4.6,
                reviews: 1876,
                badge: "Eco Friendly",
                icon: "☀️",
                features: ["10KW Output", "MPPT Technology", "Grid Tie Capability", "Remote Monitoring", "Weather Resistant", "25 Year Warranty"]
            },
            
            // Electronics Products
            {
                id: 6,
                title: "Arduino Mega 2560 - Microcontroller Board",
                description: "Versatile microcontroller board perfect for electronics projects, robotics, and IoT applications.",
                price: 45.99,
                category: "electronics",
                rating: 4.9,
                reviews: 3421,
                badge: "Popular",
                icon: "🔧",
                features: ["54 Digital I/O Pins", "16 Analog Inputs", "USB Connection", "Power Jack", "ICSP Header", "Reset Button"]
            },
            {
                id: 7,
                title: "Raspberry Pi 4 Model B - 8GB RAM",
                description: "Powerful single-board computer for learning programming, building projects, and industrial applications.",
                price: 89.99,
                category: "electronics",
                rating: 4.8,
                reviews: 2134,
                badge: "Developer Choice",
                icon: "🖥️",
                features: ["8GB LPDDR4 RAM", "Quad-core ARM CPU", "Dual 4K HDMI", "Gigabit Ethernet", "WiFi & Bluetooth", "GPIO Pins"]
            },
            {
                id: 8,
                title: "Digital Oscilloscope - 100MHz 4-Channel",
                description: "Professional digital oscilloscope for electronics testing, debugging, and signal analysis.",
                price: 899.99,
                category: "electronics",
                rating: 4.7,
                reviews: 567,
                badge: "Professional",
                icon: "📊",
                features: ["100MHz Bandwidth", "4 Channels", "Color Display", "USB Connectivity", "Waveform Generator", "Data Logging"]
            },
            {
                id: 9,
                title: "PCB Manufacturing Kit - Professional Grade",
                description: "Complete PCB manufacturing and prototyping kit with etching solution, drill bits, and tools.",
                price: 199.99,
                category: "electronics",
                rating: 4.5,
                reviews: 1234,
                badge: "Complete Kit",
                icon: "🔬",
                features: ["Etching Solution", "Drill Bits Set", "PCB Boards", "Soldering Tools", "Component Tester", "Safety Equipment"]
            },
            {
                id: 10,
                title: "Smart Home Hub - IoT Controller",
                description: "Central hub for smart home automation with support for multiple protocols and voice control.",
                price: 149.99,
                category: "electronics",
                rating: 4.6,
                reviews: 1987,
                badge: "Smart Home",
                icon: "🏡",
                features: ["Multi-Protocol Support", "Voice Control", "Mobile App", "Cloud Integration", "Local Processing", "Expandable"]
            },
            
            // Machines & Equipment
            {
                id: 11,
                title: "CNC Milling Machine - 3-Axis Desktop",
                description: "Precision desktop CNC milling machine for prototyping, small production runs, and educational purposes.",
                price: 4999.99,
                category: "machines",
                rating: 4.8,
                reviews: 456,
                badge: "Precision",
                icon: "⚙️",
                features: ["3-Axis Movement", "0.01mm Precision", "Software Included", "Safety Enclosure", "Tool Changer", "Training Support"]
            },
            {
                id: 12,
                title: "Industrial 3D Printer - Large Format",
                description: "Professional-grade 3D printer for industrial applications with large build volume and high precision.",
                price: 8999.99,
                category: "machines",
                rating: 4.7,
                reviews: 234,
                badge: "Industrial",
                icon: "🖨️",
                features: ["Large Build Volume", "High Precision", "Heated Chamber", "Multiple Materials", "Remote Monitoring", "Professional Support"]
            },
            {
                id: 13,
                title: "Laser Cutting Machine - CO2 80W",
                description: "Versatile CO2 laser cutter for wood, acrylic, fabric, and other materials with precision cutting capabilities.",
                price: 3499.99,
                category: "machines",
                rating: 4.6,
                reviews: 789,
                badge: "Versatile",
                icon: "🔥",
                features: ["80W CO2 Laser", "Large Cutting Area", "Precision Control", "Safety Features", "Design Software", "Ventilation System"]
            },
            {
                id: 14,
                title: "Hydraulic Press - 20 Ton Capacity",
                description: "Heavy-duty hydraulic press for metalworking, forming, and industrial manufacturing applications.",
                price: 2299.99,
                category: "machines",
                rating: 4.9,
                reviews: 345,
                badge: "Heavy Duty",
                icon: "🔨",
                features: ["20 Ton Capacity", "Adjustable Pressure", "Safety Guards", "Precision Control", "Durable Construction", "Easy Operation"]
            },
            {
                id: 15,
                title: "Automated Assembly Line Robot",
                description: "6-axis industrial robot arm for automated assembly, pick-and-place, and manufacturing operations.",
                price: 15999.99,
                category: "machines",
                rating: 4.8,
                reviews: 123,
                badge: "Automation",
                icon: "🤖",
                features: ["6-Axis Movement", "High Precision", "Programmable", "Safety Systems", "Vision Integration", "24/7 Operation"]
            },
            
            // Home Products
            {
                id: 16,
                title: "Smart Thermostat - WiFi Programmable",
                description: "Energy-saving smart thermostat with WiFi connectivity, learning algorithms, and mobile app control.",
                price: 199.99,
                category: "home",
                rating: 4.7,
                reviews: 2876,
                badge: "Energy Saver",
                icon: "🌡️",
                features: ["WiFi Connectivity", "Learning Algorithm", "Mobile App", "Voice Control", "Energy Reports", "Easy Installation"]
            },
            {
                id: 17,
                title: "Robot Vacuum Cleaner - AI Navigation",
                description: "Advanced robot vacuum with AI-powered navigation, mapping, and automatic dirt disposal.",
                price: 599.99,
                category: "home",
                rating: 4.6,
                reviews: 1654,
                badge: "AI Powered",
                icon: "🤖",
                features: ["AI Navigation", "Room Mapping", "Auto Disposal", "App Control", "Voice Commands", "Multi-Surface Cleaning"]
            },
            {
                id: 18,
                title: "Smart Security Camera System - 8 Channel",
                description: "Complete home security system with 8 wireless cameras, night vision, and cloud storage.",
                price: 799.99,
                category: "home",
                rating: 4.8,
                reviews: 1234,
                badge: "Security",
                icon: "📹",
                features: ["8 Wireless Cameras", "Night Vision", "Cloud Storage", "Motion Detection", "Mobile Alerts", "Two-Way Audio"]
            },
            {
                id: 19,
                title: "Smart Kitchen Appliance Set",
                description: "Connected kitchen appliances including smart oven, refrigerator controls, and cooking assistant.",
                price: 1299.99,
                category: "home",
                rating: 4.5,
                reviews: 987,
                badge: "Smart Kitchen",
                icon: "🍳",
                features: ["Smart Oven", "Fridge Controls", "Recipe Assistant", "Voice Commands", "Energy Monitoring", "App Integration"]
            },
            {
                id: 20,
                title: "Home Energy Management System",
                description: "Complete home energy monitoring and management system with solar integration and battery backup.",
                price: 2499.99,
                category: "home",
                rating: 4.7,
                reviews: 456,
                badge: "Energy Management",
                icon: "⚡",
                features: ["Energy Monitoring", "Solar Integration", "Battery Backup", "Load Management", "Cost Optimization", "Mobile Dashboard"]
            },
            
            // Industrial Products
            {
                id: 21,
                title: "Industrial Air Compressor - 100 CFM",
                description: "Heavy-duty rotary screw air compressor for industrial applications with variable speed drive.",
                price: 8999.99,
                category: "industrial",
                rating: 4.8,
                reviews: 234,
                badge: "Heavy Duty",
                icon: "💨",
                features: ["100 CFM Output", "Variable Speed Drive", "Energy Efficient", "Low Maintenance", "Remote Monitoring", "Industrial Grade"]
            },
            {
                id: 22,
                title: "Conveyor Belt System - Modular Design",
                description: "Flexible modular conveyor system for material handling in manufacturing and warehouse operations.",
                price: 5999.99,
                category: "industrial",
                rating: 4.6,
                reviews: 345,
                badge: "Modular",
                icon: "🏭",
                features: ["Modular Design", "Variable Speed", "Heavy Load Capacity", "Easy Assembly", "Safety Features", "Customizable Length"]
            },
            {
                id: 23,
                title: "Industrial Welding Station - MIG/TIG",
                description: "Professional welding station with MIG/TIG capabilities, digital controls, and safety features.",
                price: 3299.99,
                category: "industrial",
                rating: 4.9,
                reviews: 567,
                badge: "Professional",
                icon: "🔥",
                features: ["MIG/TIG Welding", "Digital Controls", "Safety Features", "Portable Design", "Multiple Materials", "Professional Grade"]
            },
            {
                id: 24,
                title: "Quality Control Inspection System",
                description: "Automated quality control system with vision inspection, measurement tools, and data logging.",
                price: 12999.99,
                category: "industrial",
                rating: 4.7,
                reviews: 123,
                badge: "Quality Control",
                icon: "🔍",
                features: ["Vision Inspection", "Precision Measurement", "Data Logging", "Statistical Analysis", "Automated Sorting", "Integration Ready"]
            },
            {
                id: 25,
                title: "Industrial Generator - 500KW Diesel",
                description: "Reliable diesel generator for industrial backup power with automatic start and load management.",
                price: 45999.99,
                category: "industrial",
                rating: 4.8,
                reviews: 89,
                badge: "Backup Power",
                icon: "⚡",
                features: ["500KW Output", "Automatic Start", "Load Management", "Fuel Efficient", "Remote Monitoring", "Weather Resistant"]
            },
            {
                id: 26,
                title: "Pneumatic Control System - Complete Kit",
                description: "Comprehensive pneumatic control system with valves, actuators, and programmable controller.",
                price: 2799.99,
                category: "industrial",
                rating: 4.6,
                reviews: 234,
                badge: "Complete System",
                icon: "🔧",
                features: ["Pneumatic Valves", "Linear Actuators", "PLC Controller", "Pressure Sensors", "Safety Valves", "Programming Software"]
            },
            {
                id: 27,
                title: "Material Handling Crane - 5 Ton",
                description: "Electric overhead crane system for heavy material handling in industrial facilities.",
                price: 25999.99,
                category: "industrial",
                rating: 4.9,
                reviews: 67,
                badge: "Heavy Lifting",
                icon: "🏗️",
                features: ["5 Ton Capacity", "Electric Operation", "Precision Control", "Safety Systems", "Remote Control", "Professional Installation"]
            },
            {
                id: 28,
                title: "Industrial Filtration System",
                description: "Advanced filtration system for industrial processes with multi-stage filtering and monitoring.",
                price: 7999.99,
                category: "industrial",
                rating: 4.7,
                reviews: 156,
                badge: "Filtration",
                icon: "🌊",
                features: ["Multi-Stage Filtering", "Automatic Backwash", "Flow Monitoring", "Chemical Resistant", "Easy Maintenance", "Custom Configurations"]
            },
            {
                id: 29,
                title: "Packaging Automation Line",
                description: "Complete automated packaging line with filling, sealing, labeling, and quality control systems.",
                price: 89999.99,
                category: "industrial",
                rating: 4.8,
                reviews: 45,
                badge: "Automation",
                icon: "📦",
                features: ["Automated Filling", "Heat Sealing", "Label Application", "Quality Control", "High Speed Operation", "Flexible Configuration"]
            },
            {
                id: 30,
                title: "Industrial Boiler System - Steam Generation",
                description: "High-efficiency industrial boiler for steam generation with advanced controls and safety systems.",
                price: 35999.99,
                category: "industrial",
                rating: 4.9,
                reviews: 78,
                badge: "Steam Power",
                icon: "♨️",
                features: ["High Efficiency", "Steam Generation", "Advanced Controls", "Safety Systems", "Low Emissions", "Remote Monitoring"]
            }
            


        ];
        
        let cart = JSON.parse(localStorage.getItem('jugaadCart')) || [];
        let currentCategory = 'all';
        let filteredProducts = [...products];
        
        // Initialize the page
        document.addEventListener('DOMContentLoaded', function() {
            loadProducts();
            updateCartCount();
            setupSearchAutocomplete();
            setupKeyboardShortcuts();
        });
        
        // Setup keyboard shortcuts
        function setupKeyboardShortcuts() {
            document.addEventListener('keydown', function(e) {
                // Escape key closes modals
                if (e.key === 'Escape') {
                    closeAllModals();
                }
                // Ctrl/Cmd + K opens search
                if ((e.ctrlKey || e.metaKey) && e.key === 'k') {
                    e.preventDefault();
                    document.getElementById('searchInput').focus();
                }
            });
        }
        
        // Load and display products
        function loadProducts() {
            const grid = document.getElementById('productsGrid');
            
            if (filteredProducts.length === 0) {
                grid.innerHTML = `
                    <div class="no-results" style="grid-column: 1 / -1;">
                        <i class="fas fa-search"></i>
                        <h3>No products found</h3>
                        <p>Try adjusting your search or filter criteria</p>
                        <button class="btn-primary" onclick="resetFilters()" style="margin-top: 15px;">Reset Filters</button>
                    </div>
                `;
                return;
            }
            
            grid.innerHTML = '';
            filteredProducts.forEach(product => {
                const productCard = createProductCard(product);
                grid.appendChild(productCard);
            });
            
            // Add event listeners to all product buttons
            setupProductButtonListeners();
        }
        
        // Setup event listeners for product buttons
        function setupProductButtonListeners() {
            // Add to Cart buttons
            document.querySelectorAll('.add-to-cart-btn').forEach(button => {
                button.addEventListener('click', function(e) {
                    e.stopPropagation();
                    const productId = parseInt(this.getAttribute('data-product-id'));
                    const product = products.find(p => p.id === productId);
                    if (product) {
                        addToCart(productId);
                        showMessage(`${product.title} added to cart!`, 'success');
                    }
                });
            });
            
            // Buy Now buttons
            document.querySelectorAll('.buy-now-btn').forEach(button => {
                button.addEventListener('click', function(e) {
                    e.stopPropagation();
                    const productId = parseInt(this.getAttribute('data-product-id'));
                    const product = products.find(p => p.id === productId);
                    if (product) {
                        // Add to cart and go directly to checkout
                        addToCart(productId);
                        showCart();
                        showMessage(`${product.title} added to cart! Proceed to checkout.`, 'success');
                    }
                });
            });
            
            // Details buttons
            document.querySelectorAll('.details-btn').forEach(button => {
                button.addEventListener('click', function(e) {
                    e.stopPropagation();
                    const productId = parseInt(this.getAttribute('data-product-id'));
                    showProductDetails(productId);
                });
            });
        }
        
        // Create product card element
        function createProductCard(product) {
            const card = document.createElement('div');
            card.className = 'product-card';
            
            const stars = '★'.repeat(Math.floor(product.rating)) + '☆'.repeat(5 - Math.floor(product.rating));
            
            card.innerHTML = `
                <div class="product-image" onclick="showProductDetails(${product.id})">
                    <span>${product.icon}</span>
                    <div class="product-badge ${product.badge.toLowerCase().replace(' ', '-')}">${product.badge}</div>
                </div>
                <div class="product-info">
                    <h3 class="product-title" onclick="showProductDetails(${product.id})">${product.title}</h3>
                    <p class="product-description" onclick="showProductDetails(${product.id})">${product.description}</p>
                    <div class="product-rating" onclick="showProductDetails(${product.id})">
                        <span class="stars">${stars}</span>
                        <span class="rating-count">(${product.reviews.toLocaleString()})</span>
                    </div>
                    <div class="product-price" onclick="showProductDetails(${product.id})">$${product.price.toFixed(2)}</div>
                    <div class="product-actions">
                        <button class="btn-primary add-to-cart-btn" data-product-id="${product.id}" type="button">
                            <i class="fas fa-cart-plus"></i> Add to Cart
                        </button>
                        <button class="btn-secondary buy-now-btn" data-product-id="${product.id}" type="button">
                            <i class="fas fa-bolt"></i> Buy Now
                        </button>
                        <button class="btn-secondary details-btn" data-product-id="${product.id}" type="button">
                            <i class="fas fa-info-circle"></i> Details
                        </button>
                    </div>
                </div>
            `;
            
            return card;
        }
        
        // Show product details in modal
        function showProductDetails(productId) {
            const product = typeof productId === 'object' ? productId : products.find(p => p.id === productId);
            if (!product) return;
            
            const modal = document.getElementById('productModal');
            const title = document.getElementById('modalTitle');
            const body = document.getElementById('modalBody');
            
            title.textContent = product.title;
            
            const stars = '★'.repeat(Math.floor(product.rating)) + '☆'.repeat(5 - Math.floor(product.rating));
            
            body.innerHTML = `
                <div style="text-align: center; margin-bottom: 20px;">
                    <div style="font-size: 4rem; margin-bottom: 15px;">${product.icon}</div>
                    <div class="product-badge ${product.badge.toLowerCase().replace(' ', '-')}" style="position: static; margin-bottom: 15px;">${product.badge}</div>
                </div>
                <p style="margin-bottom: 15px; line-height: 1.6; font-size: 1.1rem;">${product.description}</p>
                <div style="display: flex; align-items: center; gap: 10px; margin-bottom: 15px; justify-content: center;">
                    <span class="stars" style="color: var(--amazon-orange); font-size: 1.2rem;">${stars}</span>
                    <span style="font-weight: 600;">${product.rating}</span>
                    <span style="color: #666;">(${product.reviews.toLocaleString()} reviews)</span>
                </div>
                <div style="font-size: 2rem; font-weight: 700; color: var(--amazon-price); margin-bottom: 20px; text-align: center;">
                    $${product.price.toFixed(2)}
                </div>
                <h4 style="margin-bottom: 15px; color: var(--ai-primary);">Key Features:</h4>
                <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 10px; margin-bottom: 25px;">
                    ${product.features.map(feature => `
                        <div style="display: flex; align-items: center; gap: 8px; padding: 8px; background: #f8f9fa; border-radius: 6px;">
                            <i class="fas fa-check" style="color: var(--success-green);"></i>
                            <span style="font-size: 0.9rem;">${feature}</span>
                        </div>
                    `).join('')}
                </div>
                <div style="display: flex; gap: 10px;">
                    <button class="btn-primary" onclick="addToCart(${product.id}); closeModal('productModal');" style="flex: 1; font-size: 1.1rem; padding: 12px;">
                        <i class="fas fa-cart-plus"></i> Add to Cart - $${product.price.toFixed(2)}
                    </button>
                </div>
            `;
            
            modal.style.display = 'block';
        }
        
        // Add product to cart
        function addToCart(productId) {
            const product = products.find(p => p.id === productId);
            if (!product) return;
            
            const existingItem = cart.find(item => item.id === productId);
            
            if (existingItem) {
                existingItem.quantity += 1;
            } else {
                cart.push({ ...product, quantity: 1 });
            }
            
            saveCart();
            updateCartCount();
            showMessage(`${product.title} added to cart!`, 'success');
        }
        
        // Save cart to localStorage
        function saveCart() {
            localStorage.setItem('jugaadCart', JSON.stringify(cart));
        }
        
        // Update cart count display
        function updateCartCount() {
            const count = cart.reduce((total, item) => total + item.quantity, 0);
            const cartCountElement = document.getElementById('cartCount');
            cartCountElement.textContent = count;
            
            if (count > 0) {
                cartCountElement.style.display = 'flex';
                cartCountElement.classList.add('bounce');
                setTimeout(() => cartCountElement.classList.remove('bounce'), 500);
            } else {
                cartCountElement.style.display = 'none';
            }
        }
        
        // Show cart modal
        function showCart() {
            const modal = document.getElementById('cartModal');
            const cartItems = document.getElementById('cartItems');
            const cartTotal = document.getElementById('cartTotal');
            const checkoutBtn = document.getElementById('checkoutBtn');
            
            if (cart.length === 0) {
                cartItems.innerHTML = `
                    <div class="empty-cart">
                        <i class="fas fa-shopping-cart"></i>
                        <h3>Your cart is empty</h3>
                        <p>Discover amazing AI solutions to get started!</p>
                        <button class="btn-primary" onclick="closeModal('cartModal'); scrollToProducts()">Browse Products</button>
                    </div>
                `;
                cartTotal.textContent = '0.00';
                checkoutBtn.disabled = true;
            } else {
                cartItems.innerHTML = cart.map(item => `
                    <div class="cart-item">
                        <div class="cart-item-image">${item.icon}</div>
                        <div class="cart-item-info">
                            <div class="cart-item-title">${item.title}</div>
                            <div class="cart-item-price">$${item.price.toFixed(2)} each</div>
                            <div class="quantity-controls">
                                <button class="quantity-btn" onclick="updateQuantity(${item.id}, -1)" title="Decrease quantity">
                                    <i class="fas fa-minus"></i>
                                </button>
                                <span class="quantity-display">${item.quantity}</span>
                                <button class="quantity-btn" onclick="updateQuantity(${item.id}, 1)" title="Increase quantity">
                                    <i class="fas fa-plus"></i>
                                </button>
                                <button class="remove-btn" onclick="removeFromCart(${item.id})" title="Remove from cart">
                                    <i class="fas fa-trash"></i> Remove
                                </button>
                            </div>
                        </div>
                        <div style="text-align: right; font-weight: 600; color: var(--amazon-price);">
                            $${(item.price * item.quantity).toFixed(2)}
                        </div>
                    </div>
                `).join('');
                
                const total = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
                cartTotal.textContent = total.toFixed(2);
                checkoutBtn.disabled = false;
            }
            
            modal.style.display = 'block';
        }
        
        // Update item quantity in cart
        function updateQuantity(productId, change) {
            const item = cart.find(item => item.id === productId);
            if (item) {
                item.quantity += change;
                if (item.quantity <= 0) {
                    removeFromCart(productId);
                } else {
                    saveCart();
                    updateCartCount();
                    showCart(); // Refresh cart display
                }
            }
        }
        
        // Remove item from cart
        function removeFromCart(productId) {
            const item = cart.find(item => item.id === productId);
            cart = cart.filter(item => item.id !== productId);
            saveCart();
            updateCartCount();
            showCart(); // Refresh cart display
            if (item) {
                showMessage(`${item.title} removed from cart`, 'success');
            }
        }
        
        // Checkout process
        function checkout() {
            if (cart.length === 0) {
                showMessage('Your cart is empty!', 'error');
                return;
            }
            
            const total = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
            const itemCount = cart.reduce((sum, item) => sum + item.quantity, 0);
            
            // Simulate checkout process
            const checkoutBtn = document.getElementById('checkoutBtn');
            checkoutBtn.innerHTML = '<div class="loading"></div> Processing...';
            checkoutBtn.disabled = true;
            
            setTimeout(() => {
                showMessage(`Checkout successful! ${itemCount} items purchased for $${total.toFixed(2)}`, 'success');
                cart = [];
                saveCart();
                updateCartCount();
                closeModal('cartModal');
                
                // Reset button
                checkoutBtn.innerHTML = 'Proceed to Checkout';
                checkoutBtn.disabled = false;
            }, 2000);
        }
        
        // Show category products like Amazon
        function showCategory(category) {
            // Get category info
            const categoryInfo = {
                'electrical': { name: 'Electrical Products', icon: '💡', color: '#f39c12' },
                'electronics': { name: 'Electronics', icon: '🔧', color: '#3498db' },
                'machines': { name: 'Machines', icon: '⚙️', color: '#e74c3c' },
                'home': { name: 'Home Products', icon: '🏠', color: '#27ae60' },
                'industrial': { name: 'Industrial', icon: '🏭', color: '#8e44ad' }
            };
            
            const info = categoryInfo[category];
            const categoryProducts = products.filter(p => p.category === category);
            
            // Update page title and navigation
            currentCategory = category;
            
            // Update active nav item
            document.querySelectorAll('.nav-item').forEach(item => {
                item.classList.remove('active');
            });
            
            // Hide hero section and show category header
            const heroSection = document.querySelector('.hero-section');
            const categoriesSection = document.querySelector('.categories-section');
            const productsSection = document.querySelector('.products-section');
            
            heroSection.style.display = 'none';
            categoriesSection.style.display = 'none';
            
            // Create Amazon-style category header
            const categoryHeader = document.createElement('div');
            categoryHeader.className = 'category-header';
            categoryHeader.innerHTML = `
                <div style="background: linear-gradient(135deg, ${info.color}, ${info.color}dd); color: white; padding: 30px 20px; margin-bottom: 30px; border-radius: 12px;">
                    <div style="max-width: 1200px; margin: 0 auto;">
                        <div style="display: flex; align-items: center; gap: 20px; margin-bottom: 20px;">
                            <div style="font-size: 4rem;">${info.icon}</div>
                            <div>
                                <h1 style="font-size: 2.5rem; margin-bottom: 10px; font-weight: 700;">${info.name}</h1>
                                <p style="font-size: 1.2rem; opacity: 0.9;">${categoryProducts.length} products available</p>
                            </div>
                        </div>
                        
                        <div style="display: flex; gap: 15px; flex-wrap: wrap; align-items: center;">
                            <button onclick="resetFilters(); showHome()" style="background: rgba(255,255,255,0.2); color: white; border: none; padding: 8px 16px; border-radius: 20px; cursor: pointer; transition: all 0.3s;" onmouseover="this.style.background='rgba(255,255,255,0.3)'" onmouseout="this.style.background='rgba(255,255,255,0.2)'">
                                <i class="fas fa-arrow-left"></i> Back to Home
                            </button>
                            <button onclick="showAllProducts()" style="background: rgba(255,255,255,0.2); color: white; border: none; padding: 8px 16px; border-radius: 20px; cursor: pointer; transition: all 0.3s;" onmouseover="this.style.background='rgba(255,255,255,0.3)'" onmouseout="this.style.background='rgba(255,255,255,0.2)'">
                                <i class="fas fa-th"></i> All Categories
                            </button>
                            <div style="background: rgba(255,255,255,0.2); padding: 8px 16px; border-radius: 20px; font-size: 0.9rem;">
                                <i class="fas fa-tag"></i> Best Deals Available
                            </div>
                            <div style="background: rgba(255,255,255,0.2); padding: 8px 16px; border-radius: 20px; font-size: 0.9rem;">
                                <i class="fas fa-shipping-fast"></i> Fast Shipping
                            </div>
                        </div>
                    </div>
                </div>
            `;
            
            // Insert category header before products section
            const container = document.querySelector('.container');
            const existingHeader = container.querySelector('.category-header');
            if (existingHeader) {
                existingHeader.remove();
            }
            container.insertBefore(categoryHeader, productsSection);
            
            // Update products section title
            const sectionTitle = productsSection.querySelector('.section-title');
            sectionTitle.innerHTML = `${info.icon} ${info.name} <span style="color: #666; font-size: 1rem; font-weight: normal;">(${categoryProducts.length} products)</span>`;
            
            // Add category-specific filters
            const productsHeader = productsSection.querySelector('.products-header');
            const filterSort = productsHeader.querySelector('.filter-sort');
            
            // Add category-specific price filter
            const existingPriceFilter = document.getElementById('priceFilter');
            existingPriceFilter.innerHTML = `
                <option value="all">All Prices</option>
                <option value="free">Free</option>
                <option value="under100">Under $100</option>
                <option value="under500">Under $500</option>
                <option value="under1000">Under $1,000</option>
                <option value="under5000">Under $5,000</option>
                <option value="premium">Premium ($5,000+)</option>
            `;
            
            // Add category-specific features filter
            let featuresFilter = document.getElementById('featuresFilter');
            if (!featuresFilter) {
                featuresFilter = document.createElement('select');
                featuresFilter.className = 'filter-select';
                featuresFilter.id = 'featuresFilter';
                featuresFilter.onchange = filterProducts;
                filterSort.insertBefore(featuresFilter, filterSort.firstChild);
            }
            
            // Get unique features for this category
            const allFeatures = [...new Set(categoryProducts.flatMap(p => p.features))];
            featuresFilter.innerHTML = `
                <option value="all">All Features</option>
                ${allFeatures.slice(0, 8).map(feature => `<option value="${feature.toLowerCase()}">${feature}</option>`).join('')}
            `;
            
            // Add rating filter
            let ratingFilter = document.getElementById('ratingFilter');
            if (!ratingFilter) {
                ratingFilter = document.createElement('select');
                ratingFilter.className = 'filter-select';
                ratingFilter.id = 'ratingFilter';
                ratingFilter.onchange = filterProducts;
                filterSort.insertBefore(ratingFilter, filterSort.firstChild);
            }
            
            ratingFilter.innerHTML = `
                <option value="all">All Ratings</option>
                <option value="4.5">4.5★ & Up</option>
                <option value="4.0">4.0★ & Up</option>
                <option value="3.5">3.5★ & Up</option>
                <option value="3.0">3.0★ & Up</option>
            `;
            
            // Filter and display products
            filteredProducts = categoryProducts;
            loadProducts();
            
            // Scroll to products
            scrollToProducts();
            
            // Show success message
            showMessage(`Showing ${categoryProducts.length} ${info.name.toLowerCase()}`, 'success');
        }
        
        // Filter products by category (for the "View All" button)
        function filterByCategory(category) {
            currentCategory = category;
            
            // Update active nav item
            document.querySelectorAll('.nav-item').forEach(item => {
                item.classList.remove('active');
            });
            
            // Filter products
            applyFilters();
            scrollToProducts();
            showMessage(`Showing all ${category} products`, 'success');
        }
        
        // Apply all filters
        function applyFilters() {
            let filtered = [...products];
            
            // Apply category filter
            if (currentCategory !== 'all' && currentCategory !== 'products' && currentCategory !== 'services') {
                filtered = filtered.filter(product => product.category === currentCategory);
            } else if (currentCategory === 'products') {
                filtered = filtered.filter(product => 
                    ['electrical', 'electronics', 'machines', 'home'].includes(product.category)
                );
            } else if (currentCategory === 'services') {
                filtered = filtered.filter(product => 
                    product.category === 'industrial' || product.title.toLowerCase().includes('service') || 
                    product.title.toLowerCase().includes('system') || product.title.toLowerCase().includes('solution')
                );
            }
            
            // Apply price filter
            const priceFilter = document.getElementById('priceFilter').value;
            switch (priceFilter) {
                case 'free':
                    filtered = filtered.filter(product => product.price === 0);
                    break;
                case 'under100':
                    filtered = filtered.filter(product => product.price < 100);
                    break;
                case 'under500':
                    filtered = filtered.filter(product => product.price < 500);
                    break;
                case 'under1000':
                    filtered = filtered.filter(product => product.price < 1000);
                    break;
                case 'under5000':
                    filtered = filtered.filter(product => product.price < 5000);
                    break;
                case 'premium':
                    filtered = filtered.filter(product => product.price >= 5000);
                    break;
            }
            
            // Apply features filter
            const featuresFilter = document.getElementById('featuresFilter');
            if (featuresFilter && featuresFilter.value !== 'all') {
                const selectedFeature = featuresFilter.value;
                filtered = filtered.filter(product => 
                    product.features.some(feature => feature.toLowerCase().includes(selectedFeature))
                );
            }
            
            // Apply rating filter
            const ratingFilter = document.getElementById('ratingFilter');
            if (ratingFilter && ratingFilter.value !== 'all') {
                const minRating = parseFloat(ratingFilter.value);
                filtered = filtered.filter(product => product.rating >= minRating);
            }
            
            filteredProducts = filtered;
            sortProducts();
        }
        
        // Filter products by price
        function filterProducts() {
            applyFilters();
        }
        
        // Sort products
        function sortProducts() {
            const sortBy = document.getElementById('sortBy').value;
            
            switch (sortBy) {
                case 'price-low':
                    filteredProducts.sort((a, b) => a.price - b.price);
                    break;
                case 'price-high':
                    filteredProducts.sort((a, b) => b.price - a.price);
                    break;
                case 'rating':
                    filteredProducts.sort((a, b) => b.rating - a.rating);
                    break;
                case 'newest':
                    filteredProducts.sort((a, b) => b.id - a.id);
                    break;
                case 'popular':
                    filteredProducts.sort((a, b) => b.reviews - a.reviews);
                    break;
                default:
                    // Featured - restore original order within current filters
                    applyFilters();
                    return;
            }
            
            loadProducts();
        }
        
        // Reset all filters
        function resetFilters() {
            currentCategory = 'all';
            document.getElementById('priceFilter').value = 'all';
            document.getElementById('sortBy').value = 'featured';
            document.getElementById('searchInput').value = '';
            
            // Update active nav item
            document.querySelectorAll('.nav-item').forEach(item => {
                item.classList.remove('active');
            });
            document.querySelector('.nav-item').classList.add('active');
            
            filteredProducts = [...products];
            loadProducts();
        }
        
        // Search functionality
        function performSearch() {
            const query = document.getElementById('searchInput').value.toLowerCase().trim();
            const category = document.getElementById('searchCategory').value;
            
            if (!query) {
                showCategory(category === 'all' ? 'all' : category);
                return;
            }
            
            let filtered = products.filter(product => 
                product.title.toLowerCase().includes(query) ||
                product.description.toLowerCase().includes(query) ||
                product.features.some(feature => feature.toLowerCase().includes(query)) ||
                product.category.toLowerCase().includes(query)
            );
            
            if (category !== 'all') {
                filtered = filtered.filter(product => product.category === category);
            }
            
            filteredProducts = filtered;
            loadProducts();
            
            // Hide search results
            document.getElementById('searchResults').style.display = 'none';
            
            // Show search results message
            if (filtered.length === 0) {
                showMessage(`No results found for "${query}"`, 'error');
            } else {
                showMessage(`Found ${filtered.length} results for "${query}"`, 'success');
            }
        }
        
        // Setup search autocomplete
        function setupSearchAutocomplete() {
            const searchInput = document.getElementById('searchInput');
            const searchResults = document.getElementById('searchResults');
            
            searchInput.addEventListener('input', function() {
                const query = this.value.toLowerCase().trim();
                
                if (query.length < 2) {
                    searchResults.style.display = 'none';
                    return;
                }
                
                const suggestions = products.filter(product => 
                    product.title.toLowerCase().includes(query) ||
                    product.description.toLowerCase().includes(query) ||
                    product.features.some(feature => feature.toLowerCase().includes(query))
                ).slice(0, 5);
                
                if (suggestions.length > 0) {
                    searchResults.innerHTML = suggestions.map(product => `
                        <div class="search-item" onclick="selectSearchItem('${product.title.replace(/'/g, "\\'")}', ${product.id})">
                            <span style="font-size: 1.2rem;">${product.icon}</span>
                            <div>
                                <div style="font-weight: 600;">${product.title}</div>
                                <div style="font-size: 0.9rem; color: #666;">${product.category} • $${product.price}</div>
                            </div>
                        </div>
                    `).join('');
                    searchResults.style.display = 'block';
                } else {
                    searchResults.innerHTML = `
                        <div class="search-item" style="color: #666; cursor: default;">
                            <i class="fas fa-search"></i>
                            <span>No suggestions found</span>
                        </div>
                    `;
                    searchResults.style.display = 'block';
                }
            });
            
            // Hide search results when clicking outside
            document.addEventListener('click', function(e) {
                if (!searchInput.contains(e.target) && !searchResults.contains(e.target)) {
                    searchResults.style.display = 'none';
                }
            });
        }
        
        // Select search item
        function selectSearchItem(title, productId) {
            document.getElementById('searchInput').value = title;
            document.getElementById('searchResults').style.display = 'none';
            
            // Show product details
            if (productId) {
                showProductDetails(productId);
            } else {
                performSearch();
            }
        }
        
        // Show success/error message
        function showMessage(message, type = 'success') {
            const messageBox = document.getElementById('messageBox');
            const messageText = document.getElementById('messageText');
            
            messageText.textContent = message;
            messageBox.className = `message ${type}`;
            
            // Update icon based on type
            const icon = messageBox.querySelector('i');
            if (type === 'success') {
                icon.className = 'fas fa-check-circle';
            } else if (type === 'error') {
                icon.className = 'fas fa-exclamation-circle';
            }
            
            messageBox.classList.add('show');
            
            setTimeout(() => {
                messageBox.classList.remove('show');
            }, 4000);
        }
        
        // Modal functions
        function closeModal(modalId) {
            document.getElementById(modalId).style.display = 'none';
        }
        
        function closeAllModals() {
            document.querySelectorAll('.modal').forEach(modal => {
                modal.style.display = 'none';
            });
        }
        
        // Close modal when clicking outside
        window.onclick = function(event) {
            const modals = document.querySelectorAll('.modal');
            modals.forEach(modal => {
                if (event.target === modal) {
                    modal.style.display = 'none';
                }
            });
        }
        
        // Header action functions
        function showAccount() {
            document.getElementById('accountModal').style.display = 'block';
        }
        
        function showOrders() {
            document.getElementById('ordersModal').style.display = 'block';
        }
        
        // Navigation functions
        function showHome(element) {
            // Update active nav item
            document.querySelectorAll('.nav-item').forEach(item => {
                item.classList.remove('active');
            });
            if (element) {
                element.classList.add('active');
            }
            
            // Restore original layout
            const heroSection = document.querySelector('.hero-section');
            const categoriesSection = document.querySelector('.categories-section');
            const productsSection = document.querySelector('.products-section');
            const categoryHeader = document.querySelector('.category-header');
            const servicesPage = document.querySelector('.services-page');
            
            // Show hero and categories sections
            heroSection.style.display = 'block';
            categoriesSection.style.display = 'block';
            productsSection.style.display = 'block';
            
            // Remove category header if exists
            if (categoryHeader) {
                categoryHeader.remove();
            }
            
            // Remove services page if exists
            if (servicesPage) {
                servicesPage.remove();
            }
            
            // Reset products section title
            const sectionTitle = productsSection.querySelector('.section-title');
            sectionTitle.innerHTML = 'Featured Products';
            
            // Remove extra filters
            const featuresFilter = document.getElementById('featuresFilter');
            const ratingFilter = document.getElementById('ratingFilter');
            if (featuresFilter) featuresFilter.remove();
            if (ratingFilter) ratingFilter.remove();
            
            // Reset price filter options
            const priceFilter = document.getElementById('priceFilter');
            priceFilter.innerHTML = `
                <option value="all">All Prices</option>
                <option value="free">Free</option>
                <option value="under100">Under $100</option>
                <option value="under500">Under $500</option>
                <option value="premium">Premium ($500+)</option>
            `;
            
            // Show all products and scroll to top
            currentCategory = 'all';
            filteredProducts = [...products];
            loadProducts();
            window.scrollTo({ top: 0, behavior: 'smooth' });
            showMessage('Welcome to JUGAAD AI Marketplace!', 'success');
        }
        
        function showAllProducts(element) {
            // Update active nav item
            document.querySelectorAll('.nav-item').forEach(item => {
                item.classList.remove('active');
            });
            if (element) {
                element.classList.add('active');
            }
            
            // Show only products (filtering out industrial)
            currentCategory = 'products';
            filteredProducts = products.filter(product => 
                ['electrical', 'electronics', 'machines', 'home'].includes(product.category)
            );
            loadProducts();
            scrollToProducts();
            showMessage('Showing all products', 'success');
        }
        
        function showServices(element) {
            // Update active nav item
            document.querySelectorAll('.nav-item').forEach(item => {
                item.classList.remove('active');
            });
            if (element) {
                element.classList.add('active');
            }
            
            // Hide hero and categories sections
            const heroSection = document.querySelector('.hero-section');
            const categoriesSection = document.querySelector('.categories-section');
            const productsSection = document.querySelector('.products-section');
            
            heroSection.style.display = 'none';
            categoriesSection.style.display = 'none';
            
            // Create services page
            const servicesPage = document.createElement('div');
            servicesPage.className = 'services-page';
            servicesPage.innerHTML = `
                <div style="background: linear-gradient(135deg, #2c3e50, #3498db); color: white; padding: 40px 20px; margin-bottom: 30px; border-radius: 12px;">
                    <div style="max-width: 1200px; margin: 0 auto; text-align: center;">
                        <div style="font-size: 4rem; margin-bottom: 20px;">🔧</div>
                        <h1 style="font-size: 2.5rem; margin-bottom: 15px; font-weight: 700;">Professional Services</h1>
                        <p style="font-size: 1.2rem; opacity: 0.9; margin-bottom: 25px;">Complete electrical, industrial, and mechanical solutions for your business</p>
                        <div style="display: flex; gap: 15px; justify-content: center; flex-wrap: wrap;">
                            <button onclick="resetFilters(); showHome()" style="background: rgba(255,255,255,0.2); color: white; border: none; padding: 8px 16px; border-radius: 20px; cursor: pointer; transition: all 0.3s;" onmouseover="this.style.background='rgba(255,255,255,0.3)'" onmouseout="this.style.background='rgba(255,255,255,0.2)'">
                                <i class="fas fa-arrow-left"></i> Back to Home
                            </button>
                            <div style="background: rgba(255,255,255,0.2); padding: 8px 16px; border-radius: 20px; font-size: 0.9rem;">
                                <i class="fas fa-shield-alt"></i> Licensed & Insured
                            </div>
                            <div style="background: rgba(255,255,255,0.2); padding: 8px 16px; border-radius: 20px; font-size: 0.9rem;">
                                <i class="fas fa-clock"></i> 24/7 Emergency Service
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="services-grid" style="display: grid; gap: 30px; margin-bottom: 40px;">
                    <!-- Home Services -->
                    <div class="service-category" style="background: white; border-radius: 12px; overflow: hidden; box-shadow: 0 4px 15px rgba(0,0,0,0.1);">
                        <div style="background: linear-gradient(45deg, #27ae60, #2ecc71); color: white; padding: 25px; text-align: center;">
                            <div style="font-size: 3rem; margin-bottom: 15px;">🏠</div>
                            <h2 style="font-size: 1.8rem; margin-bottom: 10px;">Home Services</h2>
                            <p style="opacity: 0.9;">Complete electrical and power solutions for your home</p>
                        </div>
                        
                        <div style="padding: 25px;">
                            <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 20px;">
                                <!-- Main Power Supply -->
                                <div class="service-card" style="border: 1px solid #e0e0e0; border-radius: 8px; overflow: hidden; transition: all 0.3s; cursor: pointer;" onclick="showServiceDetails('manpower-supply')">
                                    <div style="height: 200px; background: linear-gradient(45deg, #f39c12, #e67e22); display: flex; align-items: center; justify-content: center; position: relative;">
                                        <div style="font-size: 4rem; color: white;">👷</div>
                                        <div style="position: absolute; top: 10px; right: 10px; background: rgba(255,255,255,0.9); padding: 5px 10px; border-radius: 15px; font-size: 0.8rem; color: #333;">
                                            <i class="fas fa-users"></i> Team Available
                                        </div>
                                    </div>
                                    <div style="padding: 15px;">
                                        <h4 style="margin-bottom: 10px; color: #2c3e50;">Manpower Supply Services</h4>
                                        <p style="color: #666; font-size: 0.9rem; margin-bottom: 15px;">Professional engineers, electricians, helpers, and supervisors for your projects.</p>
                                        <div style="display: flex; justify-content: center; align-items: center;">
                                            <button class="btn-primary" style="padding: 8px 15px; font-size: 0.9rem;">Get Quote</button>
                                        </div>
                                    </div>
                                </div>
                                
                                <!-- Electrical Works -->
                                <div class="service-card" style="border: 1px solid #e0e0e0; border-radius: 8px; overflow: hidden; transition: all 0.3s; cursor: pointer;" onclick="showServiceDetails('home-electrical')">
                                    <div style="height: 200px; background: linear-gradient(45deg, #3498db, #2980b9); display: flex; align-items: center; justify-content: center; position: relative;">
                                        <div style="font-size: 4rem; color: white;">🔌</div>
                                        <div style="position: absolute; top: 10px; right: 10px; background: rgba(255,255,255,0.9); padding: 5px 10px; border-radius: 15px; font-size: 0.8rem; color: #333;">
                                            <i class="fas fa-images"></i> Gallery
                                        </div>
                                    </div>
                                    <div style="padding: 15px;">
                                        <h4 style="margin-bottom: 10px; color: #2c3e50;">Electrical & Electronics Works</h4>
                                        <p style="color: #666; font-size: 0.9rem; margin-bottom: 15px;">Wiring, outlets, switches, smart home automation, and electrical repairs.</p>
                                        <div style="display: flex; justify-content: center; align-items: center;">
                                            <button class="btn-primary" style="padding: 8px 15px; font-size: 0.9rem;">Get Quote</button>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Industrial Services -->
                    <div class="service-category" style="background: white; border-radius: 12px; overflow: hidden; box-shadow: 0 4px 15px rgba(0,0,0,0.1);">
                        <div style="background: linear-gradient(45deg, #e74c3c, #c0392b); color: white; padding: 25px; text-align: center;">
                            <div style="font-size: 3rem; margin-bottom: 15px;">🏭</div>
                            <h2 style="font-size: 1.8rem; margin-bottom: 10px;">Industrial Services</h2>
                            <p style="opacity: 0.9;">Advanced industrial solutions and automation systems</p>
                        </div>
                        
                        <div style="padding: 25px;">
                            <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 20px;">
                                <!-- Industrial Works -->
                                <div class="service-card" style="border: 1px solid #e0e0e0; border-radius: 8px; overflow: hidden; transition: all 0.3s; cursor: pointer;" onclick="showServiceDetails('industrial-works')">
                                    <div style="height: 200px; background: linear-gradient(45deg, #8e44ad, #9b59b6); display: flex; align-items: center; justify-content: center; position: relative;">
                                        <div style="font-size: 4rem; color: white;">⚙️</div>
                                        <div style="position: absolute; top: 10px; right: 10px; background: rgba(255,255,255,0.9); padding: 5px 10px; border-radius: 15px; font-size: 0.8rem; color: #333;">
                                            <i class="fas fa-video"></i> Demo Video
                                        </div>
                                    </div>
                                    <div style="padding: 15px;">
                                        <h4 style="margin-bottom: 10px; color: #2c3e50;">Industrial Electrical Works</h4>
                                        <p style="color: #666; font-size: 0.9rem; margin-bottom: 15px;">Heavy-duty electrical installations, motor controls, and industrial power systems.</p>
                                        <div style="display: flex; justify-content: center; align-items: center;">
                                            <button class="btn-primary" style="padding: 8px 15px; font-size: 0.9rem;">Get Quote</button>
                                        </div>
                                    </div>
                                </div>
                                
                                <!-- Industrial Automation -->
                                <div class="service-card" style="border: 1px solid #e0e0e0; border-radius: 8px; overflow: hidden; transition: all 0.3s; cursor: pointer;" onclick="showServiceDetails('industrial-automation')">
                                    <div style="height: 200px; background: linear-gradient(45deg, #1abc9c, #16a085); display: flex; align-items: center; justify-content: center; position: relative;">
                                        <div style="font-size: 4rem; color: white;">🤖</div>
                                        <div style="position: absolute; top: 10px; right: 10px; background: rgba(255,255,255,0.9); padding: 5px 10px; border-radius: 15px; font-size: 0.8rem; color: #333;">
                                            <i class="fas fa-play-circle"></i> Live Demo
                                        </div>
                                    </div>
                                    <div style="padding: 15px;">
                                        <h4 style="margin-bottom: 10px; color: #2c3e50;">Industrial Automation</h4>
                                        <p style="color: #666; font-size: 0.9rem; margin-bottom: 15px;">PLC programming, SCADA systems, robotics, and process automation solutions.</p>
                                        <div style="display: flex; justify-content: center; align-items: center;">
                                            <button class="btn-primary" style="padding: 8px 15px; font-size: 0.9rem;">Get Quote</button>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Civil & Mechanical Services -->
                    <div class="service-category" style="background: white; border-radius: 12px; overflow: hidden; box-shadow: 0 4px 15px rgba(0,0,0,0.1);">
                        <div style="background: linear-gradient(45deg, #f39c12, #d68910); color: white; padding: 25px; text-align: center;">
                            <div style="font-size: 3rem; margin-bottom: 15px;">🏗️</div>
                            <h2 style="font-size: 1.8rem; margin-bottom: 10px;">Civil & Mechanical Works</h2>
                            <p style="opacity: 0.9;">Construction, installation, and mechanical engineering services</p>
                        </div>
                        
                        <div style="padding: 25px;">
                            <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 20px;">
                                <!-- Civil Works -->
                                <div class="service-card" style="border: 1px solid #e0e0e0; border-radius: 8px; overflow: hidden; transition: all 0.3s; cursor: pointer;" onclick="showServiceDetails('civil-works')">
                                    <div style="height: 200px; background: linear-gradient(45deg, #34495e, #2c3e50); display: flex; align-items: center; justify-content: center; position: relative;">
                                        <div style="font-size: 4rem; color: white;">🏢</div>
                                        <div style="position: absolute; top: 10px; right: 10px; background: rgba(255,255,255,0.9); padding: 5px 10px; border-radius: 15px; font-size: 0.8rem; color: #333;">
                                            <i class="fas fa-camera"></i> Project Gallery
                                        </div>
                                    </div>
                                    <div style="padding: 15px;">
                                        <h4 style="margin-bottom: 10px; color: #2c3e50;">Civil Construction Works</h4>
                                        <p style="color: #666; font-size: 0.9rem; margin-bottom: 15px;">Foundation work, structural installations, and civil engineering projects.</p>
                                        <div style="display: flex; justify-content: center; align-items: center;">
                                            <button class="btn-primary" style="padding: 8px 15px; font-size: 0.9rem;">Get Quote</button>
                                        </div>
                                    </div>
                                </div>
                                
                                <!-- Mechanical Works -->
                                <div class="service-card" style="border: 1px solid #e0e0e0; border-radius: 8px; overflow: hidden; transition: all 0.3s; cursor: pointer;" onclick="showServiceDetails('mechanical-works')">
                                    <div style="height: 200px; background: linear-gradient(45deg, #e67e22, #d35400); display: flex; align-items: center; justify-content: center; position: relative;">
                                        <div style="font-size: 4rem; color: white;">🔧</div>
                                        <div style="position: absolute; top: 10px; right: 10px; background: rgba(255,255,255,0.9); padding: 5px 10px; border-radius: 15px; font-size: 0.8rem; color: #333;">
                                            <i class="fas fa-tools"></i> Equipment Demo
                                        </div>
                                    </div>
                                    <div style="padding: 15px;">
                                        <h4 style="margin-bottom: 10px; color: #2c3e50;">Mechanical Engineering Works</h4>
                                        <p style="color: #666; font-size: 0.9rem; margin-bottom: 15px;">HVAC systems, piping, machinery installation, and mechanical maintenance.</p>
                                        <div style="display: flex; justify-content: center; align-items: center;">
                                            <button class="btn-primary" style="padding: 8px 15px; font-size: 0.9rem;">Get Quote</button>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- Why Choose Our Services -->
                <div style="background: white; border-radius: 12px; padding: 30px; margin-bottom: 30px; box-shadow: 0 4px 15px rgba(0,0,0,0.1);">
                    <h2 style="text-align: center; margin-bottom: 30px; color: #2c3e50;">Why Choose JUGAAD AI Services?</h2>
                    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 25px;">
                        <div style="text-align: center; padding: 20px;">
                            <i class="fas fa-certificate" style="font-size: 3rem; color: #27ae60; margin-bottom: 15px;"></i>
                            <h4 style="margin-bottom: 10px; color: #2c3e50;">Certified Professionals</h4>
                            <p style="color: #666;">Licensed and certified technicians with years of experience</p>
                        </div>
                        <div style="text-align: center; padding: 20px;">
                            <i class="fas fa-clock" style="font-size: 3rem; color: #3498db; margin-bottom: 15px;"></i>
                            <h4 style="margin-bottom: 10px; color: #2c3e50;">24/7 Emergency Service</h4>
                            <p style="color: #666;">Round-the-clock emergency support for critical issues</p>
                        </div>
                        <div style="text-align: center; padding: 20px;">
                            <i class="fas fa-shield-alt" style="font-size: 3rem; color: #e74c3c; margin-bottom: 15px;"></i>
                            <h4 style="margin-bottom: 10px; color: #2c3e50;">Fully Insured</h4>
                            <p style="color: #666;">Complete insurance coverage for all our services</p>
                        </div>
                        <div style="text-align: center; padding: 20px;">
                            <i class="fas fa-award" style="font-size: 3rem; color: #f39c12; margin-bottom: 15px;"></i>
                            <h4 style="margin-bottom: 10px; color: #2c3e50;">Quality Guarantee</h4>
                            <p style="color: #666;">100% satisfaction guarantee on all our work</p>
                        </div>
                    </div>
                </div>
                
                <!-- Contact for Services -->
                <div style="background: linear-gradient(45deg, #2c3e50, #34495e); color: white; border-radius: 12px; padding: 30px; text-align: center;">
                    <h2 style="margin-bottom: 20px;">Ready to Get Started?</h2>
                    <p style="margin-bottom: 25px; font-size: 1.1rem; opacity: 0.9;">Contact us today for a free consultation and quote</p>
                    <div style="display: flex; gap: 15px; justify-content: center; flex-wrap: wrap;">
                        <button class="btn-primary" onclick="showMessage('Service booking system coming soon! Call +1-800-SERVICES', 'success')" style="background: #27ae60; padding: 12px 25px; font-size: 1.1rem;">
                            <i class="fas fa-phone"></i> Call Now: +1-800-SERVICES
                        </button>
                        <button class="btn-secondary" onclick="showMessage('Service request form will be sent to your email', 'success')" style="color: white; border-color: white; padding: 12px 25px; font-size: 1.1rem;">
                            <i class="fas fa-envelope"></i> Request Quote
                        </button>
                    </div>
                </div>
            `;
            
            // Remove existing category header and insert services page
            const container = document.querySelector('.container');
            const existingHeader = container.querySelector('.category-header');
            if (existingHeader) {
                existingHeader.remove();
            }
            
            const existingServicesPage = container.querySelector('.services-page');
            if (existingServicesPage) {
                existingServicesPage.remove();
            }
            
            container.insertBefore(servicesPage, productsSection);
            productsSection.style.display = 'none';
            
            // Add hover effects to service cards
            setTimeout(() => {
                document.querySelectorAll('.service-card').forEach(card => {
                    card.addEventListener('mouseenter', function() {
                        this.style.transform = 'translateY(-5px)';
                        this.style.boxShadow = '0 8px 25px rgba(0,0,0,0.15)';
                    });
                    
                    card.addEventListener('mouseleave', function() {
                        this.style.transform = 'translateY(0)';
                        this.style.boxShadow = '0 2px 10px rgba(0,0,0,0.1)';
                    });
                });
            }, 100);
            
            scrollToProducts();
            showMessage('Professional services available - Get your free quote today!', 'success');
        }
        
        function showAbout(element) {
            // Update active nav item
            document.querySelectorAll('.nav-item').forEach(item => {
                item.classList.remove('active');
            });
            if (element) {
                element.classList.add('active');
            }
            
            document.getElementById('aboutModal').style.display = 'block';
        }
        
        function showCareer(element) {
            // Update active nav item
            document.querySelectorAll('.nav-item').forEach(item => {
                item.classList.remove('active');
            });
            if (element) {
                element.classList.add('active');
            }
            
            document.getElementById('careerModal').style.display = 'block';
        }
        
        function showVendorRegistration(element) {
            // Update active nav item
            document.querySelectorAll('.nav-item').forEach(item => {
                item.classList.remove('active');
            });
            if (element) {
                element.classList.add('active');
            }
            
            document.getElementById('vendorModal').style.display = 'block';
        }
        
        // Support modal function
        function showSupportModal(type) {
            const modal = document.getElementById('supportModal');
            const title = document.getElementById('supportModalTitle');
            const body = document.getElementById('supportModalBody');
            
            switch(type) {
                case 'help':
                    title.textContent = 'Help Center';
                    body.innerHTML = `
                        <div style="padding: 20px;">
                            <div style="text-align: center; margin-bottom: 30px;">
                                <i class="fas fa-question-circle" style="font-size: 4rem; color: var(--ai-primary); margin-bottom: 20px;"></i>
                                <h2 style="color: var(--ai-primary); margin-bottom: 15px;">How Can We Help?</h2>
                            </div>
                            
                            <div style="display: grid; gap: 20px; margin-bottom: 25px;">
                                <div style="border: 1px solid #e0e0e0; border-radius: 8px; padding: 20px;">
                                    <h4 style="color: var(--ai-primary); margin-bottom: 10px;"><i class="fas fa-shopping-cart"></i> Order Support</h4>
                                    <p style="color: #666; margin-bottom: 15px;">Need help with your orders, shipping, or returns?</p>
                                    <button class="btn-primary" onclick="showMessage('Order support: Call +1-800-JUGAAD or email orders@jugaadai.com', 'success')">Get Order Help</button>
                                </div>
                                
                                <div style="border: 1px solid #e0e0e0; border-radius: 8px; padding: 20px;">
                                    <h4 style="color: var(--ai-primary); margin-bottom: 10px;"><i class="fas fa-tools"></i> Technical Support</h4>
                                    <p style="color: #666; margin-bottom: 15px;">Having technical issues with products or installation?</p>
                                    <button class="btn-primary" onclick="showMessage('Technical support: Call +1-800-TECH-HELP or email tech@jugaadai.com', 'success')">Get Technical Help</button>
                                </div>
                                
                                <div style="border: 1px solid #e0e0e0; border-radius: 8px; padding: 20px;">
                                    <h4 style="color: var(--ai-primary); margin-bottom: 10px;"><i class="fas fa-credit-card"></i> Billing Support</h4>
                                    <p style="color: #666; margin-bottom: 15px;">Questions about payments, invoices, or billing?</p>
                                    <button class="btn-primary" onclick="showMessage('Billing support: Call +1-800-BILLING or email billing@jugaadai.com', 'success')">Get Billing Help</button>
                                </div>
                            </div>
                            
                            <div style="background: #f8f9fa; padding: 20px; border-radius: 10px; text-align: center;">
                                <h4 style="color: var(--ai-primary); margin-bottom: 15px;">24/7 Support Available</h4>
                                <p style="color: #666; margin-bottom: 15px;">Our support team is available around the clock to help you</p>
                                <div style="display: flex; gap: 10px; justify-content: center; flex-wrap: wrap;">
                                    <button class="btn-secondary" onclick="showMessage('Live chat coming soon!', 'success')">
                                        <i class="fas fa-comments"></i> Live Chat
                                    </button>
                                    <button class="btn-secondary" onclick="showMessage('Call us at +1-800-JUGAAD', 'success')">
                                        <i class="fas fa-phone"></i> Call Us
                                    </button>
                                    <button class="btn-secondary" onclick="showMessage('Email us at support@jugaadai.com', 'success')">
                                        <i class="fas fa-envelope"></i> Email Us
                                    </button>
                                </div>
                            </div>
                        </div>
                    `;
                    break;
                    
                case 'docs':
                    title.textContent = 'Documentation';
                    body.innerHTML = `
                        <div style="padding: 20px;">
                            <div style="text-align: center; margin-bottom: 30px;">
                                <i class="fas fa-book" style="font-size: 4rem; color: var(--ai-primary); margin-bottom: 20px;"></i>
                                <h2 style="color: var(--ai-primary); margin-bottom: 15px;">Product Documentation</h2>
                                <p style="color: #666;">Comprehensive guides and manuals for all our products</p>
                            </div>
                            
                            <div style="display: grid; gap: 15px; margin-bottom: 25px;">
                                <div style="border: 1px solid #e0e0e0; border-radius: 8px; padding: 15px; display: flex; align-items: center; gap: 15px;">
                                    <i class="fas fa-bolt" style="font-size: 2rem; color: var(--ai-primary);"></i>
                                    <div style="flex: 1;">
                                        <h5 style="margin-bottom: 5px;">Electrical Products Guide</h5>
                                        <p style="color: #666; font-size: 0.9rem;">Installation, safety, and maintenance guides</p>
                                    </div>
                                    <button class="btn-secondary" onclick="showMessage('Electrical guide PDF will be downloaded', 'success')">Download</button>
                                </div>
                                
                                <div style="border: 1px solid #e0e0e0; border-radius: 8px; padding: 15px; display: flex; align-items: center; gap: 15px;">
                                    <i class="fas fa-microchip" style="font-size: 2rem; color: var(--ai-primary);"></i>
                                    <div style="flex: 1;">
                                        <h5 style="margin-bottom: 5px;">Electronics Manual</h5>
                                        <p style="color: #666; font-size: 0.9rem;">Programming guides and technical specifications</p>
                                    </div>
                                    <button class="btn-secondary" onclick="showMessage('Electronics manual PDF will be downloaded', 'success')">Download</button>
                                </div>
                                
                                <div style="border: 1px solid #e0e0e0; border-radius: 8px; padding: 15px; display: flex; align-items: center; gap: 15px;">
                                    <i class="fas fa-cogs" style="font-size: 2rem; color: var(--ai-primary);"></i>
                                    <div style="flex: 1;">
                                        <h5 style="margin-bottom: 5px;">Machines Operation Guide</h5>
                                        <p style="color: #666; font-size: 0.9rem;">Setup, operation, and troubleshooting</p>
                                    </div>
                                    <button class="btn-secondary" onclick="showMessage('Machines guide PDF will be downloaded', 'success')">Download</button>
                                </div>
                                
                                <div style="border: 1px solid #e0e0e0; border-radius: 8px; padding: 15px; display: flex; align-items: center; gap: 15px;">
                                    <i class="fas fa-home" style="font-size: 2rem; color: var(--ai-primary);"></i>
                                    <div style="flex: 1;">
                                        <h5 style="margin-bottom: 5px;">Home Products Manual</h5>
                                        <p style="color: #666; font-size: 0.9rem;">Smart home setup and configuration</p>
                                    </div>
                                    <button class="btn-secondary" onclick="showMessage('Home products manual PDF will be downloaded', 'success')">Download</button>
                                </div>
                                
                                <div style="border: 1px solid #e0e0e0; border-radius: 8px; padding: 15px; display: flex; align-items: center; gap: 15px;">
                                    <i class="fas fa-industry" style="font-size: 2rem; color: var(--ai-primary);"></i>
                                    <div style="flex: 1;">
                                        <h5 style="margin-bottom: 5px;">Industrial Systems Guide</h5>
                                        <p style="color: #666; font-size: 0.9rem;">Industrial installation and maintenance</p>
                                    </div>
                                    <button class="btn-secondary" onclick="showMessage('Industrial guide PDF will be downloaded', 'success')">Download</button>
                                </div>
                            </div>
                            
                            <div style="text-align: center;">
                                <button class="btn-primary" onclick="showMessage('Complete documentation package will be emailed to you', 'success')" style="padding: 12px 30px;">
                                    <i class="fas fa-download"></i> Download All Documentation
                                </button>
                            </div>
                        </div>
                    `;
                    break;
                    
                case 'api':
                    title.textContent = 'API Reference';
                    body.innerHTML = `
                        <div style="padding: 20px;">
                            <div style="text-align: center; margin-bottom: 30px;">
                                <i class="fas fa-code" style="font-size: 4rem; color: var(--ai-primary); margin-bottom: 20px;"></i>
                                <h2 style="color: var(--ai-primary); margin-bottom: 15px;">Developer API Reference</h2>
                                <p style="color: #666;">Integrate our products with your systems using our APIs</p>
                            </div>
                            
                            <div style="background: #f8f9fa; padding: 20px; border-radius: 10px; margin-bottom: 25px;">
                                <h4 style="color: var(--ai-primary); margin-bottom: 15px;">Available APIs</h4>
                                <div style="display: grid; gap: 15px;">
                                    <div style="background: white; padding: 15px; border-radius: 8px; border-left: 4px solid var(--ai-primary);">
                                        <h5 style="margin-bottom: 8px;">Product Catalog API</h5>
                                        <p style="color: #666; font-size: 0.9rem; margin-bottom: 10px;">Access our complete product database</p>
                                        <code style="background: #f0f0f0; padding: 4px 8px; border-radius: 4px; font-size: 0.8rem;">GET /api/v1/products</code>
                                    </div>
                                    
                                    <div style="background: white; padding: 15px; border-radius: 8px; border-left: 4px solid var(--ai-primary);">
                                        <h5 style="margin-bottom: 8px;">Order Management API</h5>
                                        <p style="color: #666; font-size: 0.9rem; margin-bottom: 10px;">Create and manage orders programmatically</p>
                                        <code style="background: #f0f0f0; padding: 4px 8px; border-radius: 4px; font-size: 0.8rem;">POST /api/v1/orders</code>
                                    </div>
                                    
                                    <div style="background: white; padding: 15px; border-radius: 8px; border-left: 4px solid var(--ai-primary);">
                                        <h5 style="margin-bottom: 8px;">Inventory API</h5>
                                        <p style="color: #666; font-size: 0.9rem; margin-bottom: 10px;">Real-time inventory and pricing data</p>
                                        <code style="background: #f0f0f0; padding: 4px 8px; border-radius: 4px; font-size: 0.8rem;">GET /api/v1/inventory</code>
                                    </div>
                                    
                                    <div style="background: white; padding: 15px; border-radius: 8px; border-left: 4px solid var(--ai-primary);">
                                        <h5 style="margin-bottom: 8px;">Shipping API</h5>
                                        <p style="color: #666; font-size: 0.9rem; margin-bottom: 10px;">Track shipments and delivery status</p>
                                        <code style="background: #f0f0f0; padding: 4px 8px; border-radius: 4px; font-size: 0.8rem;">GET /api/v1/shipping/{id}</code>
                                    </div>
                                </div>
                            </div>
                            
                            <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; margin-bottom: 25px;">
                                <div style="text-align: center; padding: 15px; border: 1px solid #e0e0e0; border-radius: 8px;">
                                    <i class="fas fa-key" style="font-size: 2rem; color: var(--ai-primary); margin-bottom: 10px;"></i>
                                    <h6>API Keys</h6>
                                    <p style="font-size: 0.9rem; color: #666; margin-bottom: 10px;">Get your API credentials</p>
                                    <button class="btn-secondary" onclick="showMessage('API key generation portal coming soon!', 'success')">Generate Key</button>
                                </div>
                                
                                <div style="text-align: center; padding: 15px; border: 1px solid #e0e0e0; border-radius: 8px;">
                                    <i class="fas fa-book-open" style="font-size: 2rem; color: var(--ai-primary); margin-bottom: 10px;"></i>
                                    <h6>Documentation</h6>
                                    <p style="font-size: 0.9rem; color: #666; margin-bottom: 10px;">Complete API docs</p>
                                    <button class="btn-secondary" onclick="showMessage('API documentation will be opened in new tab', 'success')">View Docs</button>
                                </div>
                                
                                <div style="text-align: center; padding: 15px; border: 1px solid #e0e0e0; border-radius: 8px;">
                                    <i class="fas fa-flask" style="font-size: 2rem; color: var(--ai-primary); margin-bottom: 10px;"></i>
                                    <h6>Sandbox</h6>
                                    <p style="font-size: 0.9rem; color: #666; margin-bottom: 10px;">Test API endpoints</p>
                                    <button class="btn-secondary" onclick="showMessage('API sandbox environment coming soon!', 'success')">Try Sandbox</button>
                                </div>
                            </div>
                            
                            <div style="text-align: center;">
                                <button class="btn-primary" onclick="showMessage('Developer portal access will be sent to your email', 'success')" style="padding: 12px 30px;">
                                    <i class="fas fa-rocket"></i> Get Started with API
                                </button>
                            </div>
                        </div>
                    `;
                    break;
                    
                case 'contact':
                    title.textContent = 'Contact Us';
                    body.innerHTML = `
                        <div style="padding: 20px;">
                            <div style="text-align: center; margin-bottom: 30px;">
                                <i class="fas fa-envelope" style="font-size: 4rem; color: var(--ai-primary); margin-bottom: 20px;"></i>
                                <h2 style="color: var(--ai-primary); margin-bottom: 15px;">Get In Touch</h2>
                                <p style="color: #666;">We'd love to hear from you. Send us a message and we'll respond as soon as possible.</p>
                            </div>
                            
                            <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; margin-bottom: 30px;">
                                <div style="text-align: center; padding: 20px; background: #f8f9fa; border-radius: 10px;">
                                    <i class="fas fa-phone" style="font-size: 2rem; color: var(--ai-primary); margin-bottom: 15px;"></i>
                                    <h5 style="margin-bottom: 10px;">Phone Support</h5>
                                    <p style="color: #666; margin-bottom: 10px;">Call us for immediate assistance</p>
                                    <strong style="color: var(--ai-primary);">+1-800-JUGAAD</strong>
                                    <p style="font-size: 0.9rem; color: #999; margin-top: 5px;">Mon-Fri 9AM-6PM EST</p>
                                </div>
                                
                                <div style="text-align: center; padding: 20px; background: #f8f9fa; border-radius: 10px;">
                                    <i class="fas fa-envelope" style="font-size: 2rem; color: var(--ai-primary); margin-bottom: 15px;"></i>
                                    <h5 style="margin-bottom: 10px;">Email Support</h5>
                                    <p style="color: #666; margin-bottom: 10px;">Send us an email anytime</p>
                                    <strong style="color: var(--ai-primary);">support@jugaadai.com</strong>
                                    <p style="font-size: 0.9rem; color: #999; margin-top: 5px;">Response within 24 hours</p>
                                </div>
                                
                                <div style="text-align: center; padding: 20px; background: #f8f9fa; border-radius: 10px;">
                                    <i class="fas fa-map-marker-alt" style="font-size: 2rem; color: var(--ai-primary); margin-bottom: 15px;"></i>
                                    <h5 style="margin-bottom: 10px;">Visit Us</h5>
                                    <p style="color: #666; margin-bottom: 10px;">Come to our office</p>
                                    <strong style="color: var(--ai-primary);">SUMAN Enterprises HQ</strong>
                                    <p style="font-size: 0.9rem; color: #999; margin-top: 5px;">123 Tech Street, Innovation City</p>
                                </div>
                            </div>
                            
                            <div style="background: linear-gradient(45deg, var(--ai-primary), var(--ai-secondary)); color: white; padding: 25px; border-radius: 10px; margin-bottom: 20px;">
                                <h4 style="margin-bottom: 15px; text-align: center;">Quick Contact Form</h4>
                                <div style="display: grid; gap: 15px;">
                                    <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 15px;">
                                        <input type="text" placeholder="Your Name" style="padding: 10px; border: none; border-radius: 5px; outline: none;">
                                        <input type="email" placeholder="Your Email" style="padding: 10px; border: none; border-radius: 5px; outline: none;">
                                    </div>
                                    <input type="text" placeholder="Subject" style="padding: 10px; border: none; border-radius: 5px; outline: none;">
                                    <textarea placeholder="Your Message" rows="4" style="padding: 10px; border: none; border-radius: 5px; outline: none; resize: vertical;"></textarea>
                                    <button onclick="showMessage('Thank you! Your message has been sent. We will get back to you soon.', 'success'); closeModal('supportModal');" style="background: white; color: var(--ai-primary); border: none; padding: 12px 20px; border-radius: 5px; font-weight: 600; cursor: pointer; transition: all 0.3s;">
                                        <i class="fas fa-paper-plane"></i> Send Message
                                    </button>
                                </div>
                            </div>
                            
                            <div style="text-align: center;">
                                <p style="color: #666; margin-bottom: 15px;">Follow us on social media for updates</p>
                                <div style="display: flex; gap: 15px; justify-content: center;">
                                    <button class="btn-secondary" onclick="showMessage('Follow us on Twitter @JugaadAI', 'success')">
                                        <i class="fab fa-twitter"></i> Twitter
                                    </button>
                                    <button class="btn-secondary" onclick="showMessage('Connect with us on LinkedIn', 'success')">
                                        <i class="fab fa-linkedin"></i> LinkedIn
                                    </button>
                                    <button class="btn-secondary" onclick="showMessage('Subscribe to our YouTube channel', 'success')">
                                        <i class="fab fa-youtube"></i> YouTube
                                    </button>
                                </div>
                            </div>
                        </div>
                    `;
                    break;
            }
            
            modal.style.display = 'block';
        }
        
        // Utility functions
        function scrollToProducts() {
            document.getElementById('products').scrollIntoView({ 
                behavior: 'smooth',
                block: 'start'
            });
        }
        
        // Handle Enter key in search
        document.getElementById('searchInput').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                performSearch();
            }
        });
        
        // Add smooth scrolling for CTA button
        document.querySelector('.cta-button').addEventListener('click', function(e) {
            e.preventDefault();
            scrollToProducts();
        });
        
        // Add loading states for better UX
        function showLoading(element) {
            const originalContent = element.innerHTML;
            element.innerHTML = '<div class="loading"></div> Loading...';
            element.disabled = true;
            return originalContent;
        }
        
        function hideLoading(element, originalContent) {
            element.innerHTML = originalContent;
            element.disabled = false;
        }
        
        // Initialize tooltips and enhanced interactions
        document.addEventListener('DOMContentLoaded', function() {
            // Add hover effects to product cards
            document.addEventListener('mouseover', function(e) {
                if (e.target.closest('.product-card')) {
                    e.target.closest('.product-card').style.transform = 'translateY(-5px)';
                }
            });
            
            document.addEventListener('mouseout', function(e) {
                if (e.target.closest('.product-card')) {
                    e.target.closest('.product-card').style.transform = 'translateY(0)';
                }
            });
        });
        
        // Error handling for failed operations
        window.addEventListener('error', function(e) {
            console.error('Application error:', e.error);
            showMessage('An error occurred. Please try again.', 'error');
        });
        
        // Performance optimization: Debounce search
        function debounce(func, wait) {
            let timeout;
            return function executedFunction(...args) {
                const later = () => {
                    clearTimeout(timeout);
                    func(...args);
                };
                clearTimeout(timeout);
                timeout = setTimeout(later, wait);
            };
        }
        
        // Apply debouncing to search
        const debouncedSearch = debounce(performSearch, 300);
        
        // Add analytics tracking (placeholder)
        function trackEvent(eventName, properties = {}) {
            console.log('Analytics Event:', eventName, properties);
            // In a real application, you would send this to your analytics service
        }
        
        // Track important user actions
        function addToCartWithTracking(productId) {
            addToCart(productId);
            const product = products.find(p => p.id === productId);
            trackEvent('add_to_cart', {
                product_id: productId,
                product_name: product.title,
                product_price: product.price,
                product_category: product.category
            });
        }
        
        // Service details modal function
        function showServiceDetails(serviceType) {
            const modal = document.getElementById('productModal');
            const title = document.getElementById('modalTitle');
            const body = document.getElementById('modalBody');
            
            const serviceData = {
                'manpower-supply': {
                    title: 'Manpower Supply Services',
                    icon: '👷',
                    price: 'Contact for Rates',
                    description: 'Professional skilled workforce including engineers, electricians, helpers, and supervisors for all types of projects.',
                    features: [
                        'Qualified Engineers',
                        'Licensed Electricians',
                        'Skilled Helpers',
                        'Experienced Supervisors',
                        'Project Managers',
                        'Safety Coordinators'
                    ],
                    gallery: [
                        { type: 'video', title: 'Team Introduction', description: 'Meet our professional workforce and their expertise' },
                        { type: 'image', title: 'Engineering Team', description: 'Our qualified engineers at work' },
                        { type: 'image', title: 'Electrical Specialists', description: 'Licensed electricians handling complex installations' },
                        { type: 'image', title: 'Project Supervision', description: 'Experienced supervisors ensuring quality work' }
                    ]
                },
                'home-electrical': {
                    title: 'Electrical & Electronics Works',
                    icon: '🔌',
                    price: 'Contact for Quote',
                    description: 'Comprehensive electrical services including wiring, outlets, switches, smart home automation, and electrical repairs.',
                    features: [
                        'Outlet & Switch Installation',
                        'Smart Home Wiring',
                        'LED Lighting Systems',
                        'Electrical Repairs',
                        'Code Compliance',
                        'Energy Efficiency Upgrades'
                    ],
                    gallery: [
                        { type: 'image', title: 'Smart Switch Installation', description: 'Modern smart switches and outlets' },
                        { type: 'video', title: 'Wiring Techniques', description: 'Professional wiring methods and safety practices' },
                        { type: 'image', title: 'LED Lighting Setup', description: 'Energy-efficient LED lighting installation' },
                        { type: 'image', title: 'Home Automation', description: 'Complete smart home electrical system' }
                    ]
                },
                'industrial-works': {
                    title: 'Industrial Electrical Works',
                    icon: '⚙️',
                    price: 'Contact for Quote',
                    description: 'Heavy-duty electrical installations, motor controls, and industrial power systems for manufacturing facilities.',
                    features: [
                        'Motor Control Centers',
                        'Industrial Wiring',
                        'Power Distribution',
                        'Safety Systems',
                        'Maintenance Programs',
                        'Emergency Services'
                    ],
                    gallery: [
                        { type: 'video', title: 'Industrial Installation', description: 'Large-scale industrial electrical system installation' },
                        { type: 'image', title: 'Motor Control Center', description: 'Advanced motor control and monitoring systems' },
                        { type: 'image', title: 'Power Distribution', description: 'Industrial power distribution panels' },
                        { type: 'video', title: 'Safety Procedures', description: 'Industrial electrical safety protocols' }
                    ]
                },
                'industrial-automation': {
                    title: 'Industrial Automation',
                    icon: '🤖',
                    price: 'Contact for Quote',
                    description: 'Advanced automation solutions including PLC programming, SCADA systems, robotics, and process automation.',
                    features: [
                        'PLC Programming',
                        'SCADA Systems',
                        'Robotic Integration',
                        'Process Automation',
                        'HMI Development',
                        'System Integration'
                    ],
                    gallery: [
                        { type: 'video', title: 'Automation Demo', description: 'Live demonstration of automated production line' },
                        { type: 'image', title: 'PLC Control Panel', description: 'Advanced PLC control systems' },
                        { type: 'video', title: 'Robotic Assembly', description: 'Automated robotic assembly line in action' },
                        { type: 'image', title: 'SCADA Interface', description: 'Real-time monitoring and control interface' }
                    ]
                },
                'civil-works': {
                    title: 'Civil Construction Works',
                    icon: '🏢',
                    price: 'Contact for Quote',
                    description: 'Professional civil engineering services including foundation work, structural installations, and construction projects.',
                    features: [
                        'Foundation Work',
                        'Structural Installation',
                        'Site Preparation',
                        'Concrete Work',
                        'Project Management',
                        'Quality Assurance'
                    ],
                    gallery: [
                        { type: 'image', title: 'Foundation Work', description: 'Professional foundation construction' },
                        { type: 'video', title: 'Construction Process', description: 'Time-lapse of complete construction project' },
                        { type: 'image', title: 'Structural Installation', description: 'Steel and concrete structural work' },
                        { type: 'image', title: 'Completed Project', description: 'Finished civil construction project' }
                    ]
                },
                'mechanical-works': {
                    title: 'Mechanical Engineering Works',
                    icon: '🔧',
                    price: 'Contact for Quote',
                    description: 'Complete mechanical services including HVAC systems, piping, machinery installation, and maintenance.',
                    features: [
                        'HVAC Installation',
                        'Piping Systems',
                        'Machinery Setup',
                        'Preventive Maintenance',
                        'System Optimization',
                        'Emergency Repairs'
                    ],
                    gallery: [
                        { type: 'video', title: 'HVAC Installation', description: 'Complete HVAC system installation process' },
                        { type: 'image', title: 'Piping Systems', description: 'Industrial piping and plumbing work' },
                        { type: 'image', title: 'Machinery Installation', description: 'Heavy machinery installation and setup' },
                        { type: 'video', title: 'Maintenance Work', description: 'Preventive maintenance procedures' }
                    ]
                }
            };
            
            const service = serviceData[serviceType];
            if (!service) return;
            
            title.textContent = service.title;
            
            body.innerHTML = `
                <div style="text-align: center; margin-bottom: 25px;">
                    <div style="font-size: 4rem; margin-bottom: 15px;">${service.icon}</div>
                    <div style="font-size: 1.5rem; font-weight: 600; color: #27ae60; margin-bottom: 10px;">${service.price}</div>
                </div>
                
                <p style="margin-bottom: 20px; line-height: 1.6; font-size: 1.1rem; text-align: center;">${service.description}</p>
                
                <h4 style="margin-bottom: 15px; color: var(--ai-primary);">Service Features:</h4>
                <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 10px; margin-bottom: 25px;">
                    ${service.features.map(feature => `
                        <div style="display: flex; align-items: center; gap: 8px; padding: 8px; background: #f8f9fa; border-radius: 6px;">
                            <i class="fas fa-check" style="color: var(--success-green);"></i>
                            <span style="font-size: 0.9rem;">${feature}</span>
                        </div>
                    `).join('')}
                </div>
                
                <h4 style="margin-bottom: 15px; color: var(--ai-primary);">Project Gallery & Videos:</h4>
                <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 15px; margin-bottom: 25px;">
                    ${service.gallery.map((item, index) => `
                        <div style="border: 1px solid #e0e0e0; border-radius: 8px; overflow: hidden; cursor: pointer; transition: all 0.3s;" onclick="showMediaModal('${serviceType}', ${index})">
                            <div style="height: 150px; background: linear-gradient(45deg, #3498db, #2980b9); display: flex; align-items: center; justify-content: center; position: relative;">
                                <i class="fas fa-${item.type === 'video' ? 'play-circle' : 'image'}" style="font-size: 3rem; color: white;"></i>
                                <div style="position: absolute; top: 10px; right: 10px; background: rgba(0,0,0,0.7); color: white; padding: 4px 8px; border-radius: 12px; font-size: 0.8rem;">
                                    ${item.type === 'video' ? '▶ Video' : '📷 Image'}
                                </div>
                            </div>
                            <div style="padding: 12px;">
                                <h6 style="margin-bottom: 5px; font-weight: 600;">${item.title}</h6>
                                <p style="font-size: 0.8rem; color: #666; margin: 0;">${item.description}</p>
                            </div>
                        </div>
                    `).join('')}
                </div>
                
                <div style="background: linear-gradient(45deg, #27ae60, #2ecc71); color: white; padding: 20px; border-radius: 10px; margin-bottom: 20px;">
                    <h4 style="margin-bottom: 15px; text-align: center;">Get Your Free Quote Today!</h4>
                    <div style="display: grid; gap: 10px;">
                        <div style="display: flex; align-items: center; gap: 10px;">
                            <i class="fas fa-phone" style="font-size: 1.2rem;"></i>
                            <span>Call: +1-800-SERVICES for immediate consultation</span>
                        </div>
                        <div style="display: flex; align-items: center; gap: 10px;">
                            <i class="fas fa-envelope" style="font-size: 1.2rem;"></i>
                            <span>Email: services@jugaadai.com</span>
                        </div>
                        <div style="display: flex; align-items: center; gap: 10px;">
                            <i class="fas fa-clock" style="font-size: 1.2rem;"></i>
                            <span>24/7 Emergency Service Available</span>
                        </div>
                    </div>
                </div>
                
                <div style="display: flex; gap: 10px;">
                    <button class="btn-primary" onclick="showMessage('Service booking form will be sent to your email!', 'success'); closeModal('productModal');" style="flex: 1; font-size: 1.1rem; padding: 12px;">
                        <i class="fas fa-calendar-check"></i> Book Service
                    </button>
                    <button class="btn-secondary" onclick="showMessage('Quote request submitted! We will contact you within 2 hours.', 'success');" style="flex: 1; font-size: 1.1rem; padding: 12px;">
                        <i class="fas fa-calculator"></i> Get Quote
                    </button>
                </div>
            `;
            
            modal.style.display = 'block';
        }
        
        // Media modal function for showing images and videos
        function showMediaModal(serviceType, mediaIndex) {
            // Create a simple media viewer
            const mediaModal = document.createElement('div');
            mediaModal.style.cssText = `
                position: fixed;
                top: 0;
                left: 0;
                width: 100%;
                height: 100%;
                background: rgba(0,0,0,0.9);
                z-index: 3000;
                display: flex;
                align-items: center;
                justify-content: center;
                cursor: pointer;
            `;
            
            const serviceData = {
                'manpower-supply': { gallery: [
                    { type: 'video', title: 'Team Introduction', description: 'Meet our professional workforce and their expertise' },
                    { type: 'image', title: 'Engineering Team', description: 'Our qualified engineers at work' },
                    { type: 'image', title: 'Electrical Specialists', description: 'Licensed electricians handling complex installations' },
                    { type: 'image', title: 'Project Supervision', description: 'Experienced supervisors ensuring quality work' }
                ]},
                'home-electrical': { gallery: [
                    { type: 'image', title: 'Smart Switch Installation', description: 'Modern smart switches and outlets' },
                    { type: 'video', title: 'Wiring Techniques', description: 'Professional wiring methods and safety practices' },
                    { type: 'image', title: 'LED Lighting Setup', description: 'Energy-efficient LED lighting installation' },
                    { type: 'image', title: 'Home Automation', description: 'Complete smart home electrical system' }
                ]},
                'industrial-works': { gallery: [
                    { type: 'video', title: 'Industrial Installation', description: 'Large-scale industrial electrical system installation' },
                    { type: 'image', title: 'Motor Control Center', description: 'Advanced motor control and monitoring systems' },
                    { type: 'image', title: 'Power Distribution', description: 'Industrial power distribution panels' },
                    { type: 'video', title: 'Safety Procedures', description: 'Industrial electrical safety protocols' }
                ]},
                'industrial-automation': { gallery: [
                    { type: 'video', title: 'Automation Demo', description: 'Live demonstration of automated production line' },
                    { type: 'image', title: 'PLC Control Panel', description: 'Advanced PLC control systems' },
                    { type: 'video', title: 'Robotic Assembly', description: 'Automated robotic assembly line in action' },
                    { type: 'image', title: 'SCADA Interface', description: 'Real-time monitoring and control interface' }
                ]},
                'civil-works': { gallery: [
                    { type: 'image', title: 'Foundation Work', description: 'Professional foundation construction' },
                    { type: 'video', title: 'Construction Process', description: 'Time-lapse of complete construction project' },
                    { type: 'image', title: 'Structural Installation', description: 'Steel and concrete structural work' },
                    { type: 'image', title: 'Completed Project', description: 'Finished civil construction project' }
                ]},
                'mechanical-works': { gallery: [
                    { type: 'video', title: 'HVAC Installation', description: 'Complete HVAC system installation process' },
                    { type: 'image', title: 'Piping Systems', description: 'Industrial piping and plumbing work' },
                    { type: 'image', title: 'Machinery Installation', description: 'Heavy machinery installation and setup' },
                    { type: 'video', title: 'Maintenance Work', description: 'Preventive maintenance procedures' }
                ]}
            };
            
            const media = serviceData[serviceType].gallery[mediaIndex];
            
            if (media.type === 'video') {
                mediaModal.innerHTML = `
                    <div style="max-width: 80%; max-height: 80%; background: white; border-radius: 10px; padding: 20px; text-align: center;">
                        <div style="background: linear-gradient(45deg, #3498db, #2980b9); color: white; padding: 40px; border-radius: 8px; margin-bottom: 15px;">
                            <i class="fas fa-play-circle" style="font-size: 4rem; margin-bottom: 15px;"></i>
                            <h3>${media.title}</h3>
                            <p style="margin-top: 10px; opacity: 0.9;">${media.description}</p>
                            <button style="background: rgba(255,255,255,0.2); color: white; border: none; padding: 10px 20px; border-radius: 20px; margin-top: 15px; cursor: pointer;" onclick="showMessage('Video player will open in new window', 'success')">
                                <i class="fas fa-external-link-alt"></i> Watch Video
                            </button>
                        </div>
                        <p style="color: #666; font-size: 0.9rem;">Click anywhere to close</p>
                    </div>
                `;
            } else {
                mediaModal.innerHTML = `
                    <div style="max-width: 80%; max-height: 80%; background: white; border-radius: 10px; padding: 20px; text-align: center;">
                        <div style="background: linear-gradient(45deg, #27ae60, #2ecc71); color: white; padding: 40px; border-radius: 8px; margin-bottom: 15px;">
                            <i class="fas fa-image" style="font-size: 4rem; margin-bottom: 15px;"></i>
                            <h3>${media.title}</h3>
                            <p style="margin-top: 10px; opacity: 0.9;">${media.description}</p>
                            <div style="background: rgba(255,255,255,0.1); padding: 20px; border-radius: 8px; margin-top: 15px;">
                                <p style="font-size: 0.9rem; opacity: 0.8;">High-resolution project images available</p>
                            </div>
                        </div>
                        <p style="color: #666; font-size: 0.9rem;">Click anywhere to close</p>
                    </div>
                `;
            }
            
            mediaModal.onclick = function() {
                document.body.removeChild(mediaModal);
            };
            
            document.body.appendChild(mediaModal);
        }
        
        // Enhanced accessibility
        document.addEventListener('keydown', function(e) {
            // Tab navigation enhancement
            if (e.key === 'Tab') {
                document.body.classList.add('keyboard-navigation');
            }
        });
        
        document.addEventListener('mousedown', function() {
            document.body.classList.remove('keyboard-navigation');
        });
        
        // Chatbot Functionality
        let chatbotOpen = false;
        let voiceEnabled = true;
        let isRecording = false;
        let recognition = null;
        let currentLanguage = 'en';
        let chatHistory = [];
        
        // Language translations for responses
        const translations = {
            en: {
                greeting: "Hello! I'm your JUGAAD AI Assistant. How can I help you today?",
                typing: "AI is typing...",
                voiceOn: "Voice ON",
                voiceOff: "Voice OFF",
                listening: "Listening...",
                error: "Sorry, I didn't understand that. Could you please try again?",
                productHelp: "I can help you find products, check prices, or provide technical support.",
                orderHelp: "I can help you track orders, process returns, or answer billing questions.",
                techHelp: "I can provide technical support for our products and services."
            },
            es: {
                greeting: "¡Hola! Soy tu Asistente JUGAAD AI. ¿Cómo puedo ayudarte hoy?",
                typing: "IA está escribiendo...",
                voiceOn: "Voz ACTIVADA",
                voiceOff: "Voz DESACTIVADA",
                listening: "Escuchando...",
                error: "Lo siento, no entendí eso. ¿Podrías intentarlo de nuevo?",
                productHelp: "Puedo ayudarte a encontrar productos, verificar precios o brindar soporte técnico.",
                orderHelp: "Puedo ayudarte a rastrear pedidos, procesar devoluciones o responder preguntas de facturación.",
                techHelp: "Puedo brindar soporte técnico para nuestros productos y servicios."
            },
            fr: {
                greeting: "Bonjour! Je suis votre Assistant JUGAAD AI. Comment puis-je vous aider aujourd'hui?",
                typing: "L'IA tape...",
                voiceOn: "Voix ACTIVÉE",
                voiceOff: "Voix DÉSACTIVÉE",
                listening: "Écoute...",
                error: "Désolé, je n'ai pas compris. Pourriez-vous réessayer?",
                productHelp: "Je peux vous aider à trouver des produits, vérifier les prix ou fournir un support technique.",
                orderHelp: "Je peux vous aider à suivre les commandes, traiter les retours ou répondre aux questions de facturation.",
                techHelp: "Je peux fournir un support technique pour nos produits et services."
            },
            de: {
                greeting: "Hallo! Ich bin Ihr JUGAAD AI Assistent. Wie kann ich Ihnen heute helfen?",
                typing: "KI tippt...",
                voiceOn: "Stimme EIN",
                voiceOff: "Stimme AUS",
                listening: "Höre zu...",
                error: "Entschuldigung, das habe ich nicht verstanden. Könnten Sie es bitte nochmal versuchen?",
                productHelp: "Ich kann Ihnen helfen, Produkte zu finden, Preise zu überprüfen oder technischen Support zu bieten.",
                orderHelp: "Ich kann Ihnen helfen, Bestellungen zu verfolgen, Rücksendungen zu bearbeiten oder Rechnungsfragen zu beantworten.",
                techHelp: "Ich kann technischen Support für unsere Produkte und Dienstleistungen bieten."
            },
            hi: {
                greeting: "नमस्ते! मैं आपका JUGAAD AI सहायक हूं। आज मैं आपकी कैसे मदद कर सकता हूं?",
                typing: "AI टाइप कर रहा है...",
                voiceOn: "आवाज चालू",
                voiceOff: "आवाज बंद",
                listening: "सुन रहा है...",
                error: "माफ करें, मैं समझ नहीं पाया। कृपया फिर से कोशिश करें?",
                productHelp: "मैं आपको उत्पाद खोजने, कीमतें जांचने या तकनीकी सहायता प्रदान करने में मदद कर सकता हूं।",
                orderHelp: "मैं आपको ऑर्डर ट्रैक करने, रिटर्न प्रोसेस करने या बिलिंग प्रश्नों के उत्तर देने में मदद कर सकता हूं।",
                techHelp: "मैं हमारे उत्पादों और सेवाओं के लिए तकनीकी सहायता प्रदान कर सकता हूं।"
            }
        };
        
        // Initialize chatbot
        function initializeChatbot() {
            // Setup speech recognition
            if ('webkitSpeechRecognition' in window || 'SpeechRecognition' in window) {
                const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
                recognition = new SpeechRecognition();
                recognition.continuous = false;
                recognition.interimResults = false;
                recognition.lang = getLanguageCode(currentLanguage);
                
                recognition.onstart = function() {
                    isRecording = true;
                    document.getElementById('voiceInputBtn').classList.add('recording');
                    updateChatbotStatus(translations[currentLanguage].listening);
                };
                
                recognition.onresult = function(event) {
                    const transcript = event.results[0][0].transcript;
                    document.getElementById('chatInput').value = transcript;
                    sendMessage();
                };
                
                recognition.onerror = function(event) {
                    console.error('Speech recognition error:', event.error);
                    showMessage('Voice input error. Please try typing instead.', 'error');
                };
                
                recognition.onend = function() {
                    isRecording = false;
                    document.getElementById('voiceInputBtn').classList.remove('recording');
                    updateChatbotStatus('Online • Ready to help');
                };
            }
            
            // Load chat history
            const savedHistory = localStorage.getItem('jugaadChatHistory');
            if (savedHistory) {
                chatHistory = JSON.parse(savedHistory);
                displayChatHistory();
            }
        }
        
        // Get language code for speech recognition
        function getLanguageCode(lang) {
            const langCodes = {
                'en': 'en-US',
                'es': 'es-ES',
                'fr': 'fr-FR',
                'de': 'de-DE',
                'it': 'it-IT',
                'pt': 'pt-PT',
                'ru': 'ru-RU',
                'zh': 'zh-CN',
                'ja': 'ja-JP',
                'ko': 'ko-KR',
                'ar': 'ar-SA',
                'hi': 'hi-IN'
            };
            return langCodes[lang] || 'en-US';
        }
        
        // Open chatbot
        function openChatbot() {
            const container = document.getElementById('chatbotContainer');
            const toggle = document.getElementById('chatbotToggle');
            const notification = document.getElementById('chatNotification');
            
            container.style.display = 'flex';
            toggle.style.display = 'none';
            notification.style.display = 'none';
            chatbotOpen = true;
            
            // Focus on input
            setTimeout(() => {
                document.getElementById('chatInput').focus();
            }, 300);
        }
        
        // Toggle chatbot
        function toggleChatbot() {
            const container = document.getElementById('chatbotContainer');
            const toggle = document.getElementById('chatbotToggle');
            
            if (chatbotOpen) {
                container.style.display = 'none';
                toggle.style.display = 'flex';
                chatbotOpen = false;
            } else {
                openChatbot();
            }
        }
        
        // Change language
        function changeLanguage() {
            const select = document.getElementById('chatLanguage');
            currentLanguage = select.value;
            
            // Update speech recognition language
            if (recognition) {
                recognition.lang = getLanguageCode(currentLanguage);
            }
            
            // Update placeholder
            const input = document.getElementById('chatInput');
            const placeholders = {
                'en': 'Type your message...',
                'es': 'Escribe tu mensaje...',
                'fr': 'Tapez votre message...',
                'de': 'Geben Sie Ihre Nachricht ein...',
                'hi': 'अपना संदेश टाइप करें...'
            };
            input.placeholder = placeholders[currentLanguage] || placeholders['en'];
            
            // Update voice toggle text
            updateVoiceToggle();
            
            // Send language change confirmation
            const message = translations[currentLanguage]?.greeting || translations['en'].greeting;
            addBotMessage(message);
        }
        
        // Handle chat input keypress
        function handleChatKeyPress(event) {
            if (event.key === 'Enter') {
                sendMessage();
            }
        }
        
        // Send message
        function sendMessage() {
            const input = document.getElementById('chatInput');
            const message = input.value.trim();
            
            if (!message) return;
            
            // Add user message
            addUserMessage(message);
            input.value = '';
            
            // Show typing indicator
            showTypingIndicator();
            
            // Process message and respond
            setTimeout(() => {
                processMessage(message);
                hideTypingIndicator();
            }, 1000 + Math.random() * 2000);
        }
        
        // Add user message to chat
        function addUserMessage(message) {
            const messagesContainer = document.getElementById('chatbotMessages');
            const messageDiv = document.createElement('div');
            messageDiv.className = 'user-message';
            
            messageDiv.innerHTML = `
                <div class="message-avatar">
                    <i class="fas fa-user"></i>
                </div>
                <div class="message-content">
                    <p>${message}</p>
                    <div class="message-timestamp">${new Date().toLocaleTimeString()}</div>
                </div>
            `;
            
            messagesContainer.appendChild(messageDiv);
            scrollToBottom();
            
            // Save to history
            chatHistory.push({
                type: 'user',
                message: message,
                timestamp: new Date().toISOString(),
                language: currentLanguage
            });
            saveChatHistory();
        }
        
        // Add bot message to chat
        function addBotMessage(message, actions = []) {
            const messagesContainer = document.getElementById('chatbotMessages');
            const messageDiv = document.createElement('div');
            messageDiv.className = 'bot-message';
            
            let actionsHtml = '';
            if (actions.length > 0) {
                actionsHtml = `
                    <div class="message-actions">
                        ${actions.map((action, index) => `
                            <button class="action-btn" data-action-index="${index}">${action.text}</button>
                        `).join('')}
                    </div>
                `;
            }
            
            messageDiv.innerHTML = `
                <div class="message-avatar">
                    <i class="fas fa-robot"></i>
                </div>
                <div class="message-content">
                    <p>${message}</p>
                    ${actionsHtml}
                    <div class="message-timestamp">${new Date().toLocaleTimeString()}</div>
                </div>
            `;
            
            messagesContainer.appendChild(messageDiv);
            
            // Add event listeners to action buttons
            if (actions.length > 0) {
                const actionButtons = messageDiv.querySelectorAll('.action-btn');
                actionButtons.forEach((button, index) => {
                    button.addEventListener('click', function(e) {
                        e.preventDefault();
                        e.stopPropagation();
                        
                        const action = actions[index];
                        if (action && action.onclick) {
                            // Execute the action function
                            try {
                                eval(action.onclick);
                            } catch (error) {
                                console.error('Error executing action:', error);
                                // Fallback actions
                                if (action.text.includes('Browse Products')) {
                                    scrollToProducts();
                                    toggleChatbot();
                                } else if (action.text.includes('Get Support') || action.text.includes('Get Help')) {
                                    showSupportModal('help');
                                    toggleChatbot();
                                } else if (action.text.includes('Contact Us')) {
                                    showSupportModal('contact');
                                    toggleChatbot();
                                } else if (action.text.includes('View Cart')) {
                                    showCart();
                                    toggleChatbot();
                                } else if (action.text.includes('Track Order')) {
                                    showOrders();
                                    toggleChatbot();
                                } else if (action.text.includes('View Services')) {
                                    showServices();
                                    toggleChatbot();
                                } else if (action.text.includes('Documentation')) {
                                    showSupportModal('docs');
                                    toggleChatbot();
                                } else if (action.text.includes('Electrical')) {
                                    showCategory('electrical');
                                    toggleChatbot();
                                } else if (action.text.includes('Electronics')) {
                                    showCategory('electronics');
                                    toggleChatbot();
                                }
                            }
                        }
                    });
                });
            }
            
            scrollToBottom();
            
            // Speak the message if voice is enabled
            if (voiceEnabled) {
                speakMessage(message);
            }
            
            // Save to history
            chatHistory.push({
                type: 'bot',
                message: message,
                timestamp: new Date().toISOString(),
                language: currentLanguage,
                actions: actions
            });
            saveChatHistory();
        }
        
        // Process user message and generate response
        function processMessage(message) {
            const lowerMessage = message.toLowerCase();
            let response = '';
            let actions = [];
            
            // Translate message to English for processing (simulated)
            const englishMessage = translateToEnglish(lowerMessage);
            
            // Product-related queries
            if (englishMessage.includes('product') || englishMessage.includes('buy') || englishMessage.includes('price') || englishMessage.includes('electrical') || englishMessage.includes('electronics')) {
                response = getTranslation('productHelp');
                actions = [
                    { text: '🔍 Browse Products', onclick: 'scrollToProducts(); toggleChatbot();' },
                    { text: '💡 Electrical', onclick: 'showCategory("electrical"); toggleChatbot();' },
                    { text: '🔧 Electronics', onclick: 'showCategory("electronics"); toggleChatbot();' }
                ];
            }
            // Order-related queries
            else if (englishMessage.includes('order') || englishMessage.includes('track') || englishMessage.includes('shipping') || englishMessage.includes('delivery')) {
                response = getTranslation('orderHelp');
                actions = [
                    { text: '📦 Track Order', onclick: 'showOrders(); toggleChatbot();' },
                    { text: '🛒 View Cart', onclick: 'showCart(); toggleChatbot();' },
                    { text: '📞 Contact Support', onclick: 'showSupportModal("help"); toggleChatbot();' }
                ];
            }
            // Technical support
            else if (englishMessage.includes('help') || englishMessage.includes('support') || englishMessage.includes('technical') || englishMessage.includes('problem')) {
                response = getTranslation('techHelp');
                actions = [
                    { text: '📚 Documentation', onclick: 'showSupportModal("docs"); toggleChatbot();' },
                    { text: '🔧 Technical Support', onclick: 'showSupportModal("help"); toggleChatbot();' },
                    { text: '📞 Call Support', onclick: 'showMessage("Call +1-800-JUGAAD for immediate support", "success");' }
                ];
            }
            // Greeting
            else if (englishMessage.includes('hello') || englishMessage.includes('hi') || englishMessage.includes('hey') || englishMessage.includes('good')) {
                response = getTranslation('greeting');
                actions = [
                    { text: '🛍️ Browse Products', onclick: 'scrollToProducts(); toggleChatbot();' },
                    { text: '🔧 Get Support', onclick: 'showSupportModal("help"); toggleChatbot();' },
                    { text: '📞 Contact Us', onclick: 'showSupportModal("contact"); toggleChatbot();' }
                ];
            }
            // Services
            else if (englishMessage.includes('service') || englishMessage.includes('installation') || englishMessage.includes('repair')) {
                response = "I can help you with our professional services including electrical work, industrial automation, and technical support.";
                actions = [
                    { text: '🔧 View Services', onclick: 'showServices(); toggleChatbot();' },
                    { text: '📋 Get Quote', onclick: 'showMessage("Service quote request submitted!", "success");' },
                    { text: '📞 Book Service', onclick: 'showMessage("Service booking: Call +1-800-SERVICES", "success");' }
                ];
            }
            // Default response
            else {
                response = generateSmartResponse(englishMessage);
                actions = [
                    { text: '🛍️ Browse Products', onclick: 'scrollToProducts(); toggleChatbot();' },
                    { text: '🔧 Get Help', onclick: 'showSupportModal("help"); toggleChatbot();' }
                ];
            }
            
            addBotMessage(response, actions);
        }
        
        // Simulate translation to English (in real app, use translation API)
        function translateToEnglish(message) {
            // This is a simplified simulation - in a real app, you'd use Google Translate API or similar
            const commonTranslations = {
                'hola': 'hello',
                'ayuda': 'help',
                'producto': 'product',
                'precio': 'price',
                'comprar': 'buy',
                'bonjour': 'hello',
                'aide': 'help',
                'produit': 'product',
                'prix': 'price',
                'acheter': 'buy',
                'hallo': 'hello',
                'hilfe': 'help',
                'produkt': 'product',
                'preis': 'price',
                'kaufen': 'buy',
                'नमस्ते': 'hello',
                'मदद': 'help',
                'उत्पाद': 'product',
                'कीमत': 'price',
                'खरीदना': 'buy'
            };
            
            let translated = message;
            Object.keys(commonTranslations).forEach(key => {
                translated = translated.replace(new RegExp(key, 'gi'), commonTranslations[key]);
            });
            
            return translated;
        }
        
        // Get translation for current language
        function getTranslation(key) {
            return translations[currentLanguage]?.[key] || translations['en'][key];
        }
        
        // Generate smart response based on context
        function generateSmartResponse(message) {
            const responses = [
                "I understand you're looking for assistance. Let me help you find what you need.",
                "Thank you for your question. I'm here to help with products, orders, and technical support.",
                "I'm your AI assistant for JUGAAD marketplace. How can I make your experience better?",
                "I can help you with product recommendations, technical support, or order assistance.",
                "Let me assist you with that. What specific information are you looking for?"
            ];
            
            // Translate response to current language (simplified)
            let response = responses[Math.floor(Math.random() * responses.length)];
            
            // Add context-specific information
            if (message.includes('price') || message.includes('cost')) {
                response += " Our products range from free tools to premium industrial equipment.";
            } else if (message.includes('shipping') || message.includes('delivery')) {
                response += " We offer fast shipping and 24/7 order tracking.";
            }
            
            return response;
        }
        
        // Speak message using text-to-speech
        function speakMessage(message) {
            if ('speechSynthesis' in window && voiceEnabled) {
                // Cancel any ongoing speech
                speechSynthesis.cancel();
                
                const utterance = new SpeechSynthesisUtterance(message);
                utterance.lang = getLanguageCode(currentLanguage);
                utterance.rate = 0.9;
                utterance.pitch = 1;
                utterance.volume = 0.8;
                
                // Try to find a voice for the current language
                const voices = speechSynthesis.getVoices();
                const voice = voices.find(v => v.lang.startsWith(currentLanguage)) || voices[0];
                if (voice) {
                    utterance.voice = voice;
                }
                
                speechSynthesis.speak(utterance);
            }
        }
        
        // Toggle voice input
        function toggleVoiceInput() {
            if (!recognition) {
                showMessage('Voice input not supported in this browser', 'error');
                return;
            }
            
            if (isRecording) {
                recognition.stop();
            } else {
                recognition.start();
            }
        }
        
        // Toggle voice response
        function toggleVoiceResponse() {
            voiceEnabled = !voiceEnabled;
            updateVoiceToggle();
            
            if (voiceEnabled) {
                showMessage('Voice responses enabled', 'success');
            } else {
                showMessage('Voice responses disabled', 'success');
                speechSynthesis.cancel();
            }
        }
        
        // Update voice toggle button
        function updateVoiceToggle() {
            const toggle = document.getElementById('voiceToggle');
            const icon = toggle.querySelector('i');
            const text = toggle.querySelector('span');
            
            if (voiceEnabled) {
                icon.className = 'fas fa-volume-up';
                text.textContent = getTranslation('voiceOn');
                toggle.classList.remove('disabled');
            } else {
                icon.className = 'fas fa-volume-mute';
                text.textContent = getTranslation('voiceOff');
                toggle.classList.add('disabled');
            }
        }
        
        // Show typing indicator
        function showTypingIndicator() {
            const indicator = document.getElementById('typingIndicator');
            indicator.style.display = 'flex';
            updateChatbotStatus(getTranslation('typing'));
        }
        
        // Hide typing indicator
        function hideTypingIndicator() {
            const indicator = document.getElementById('typingIndicator');
            indicator.style.display = 'none';
            updateChatbotStatus('Online • Ready to help');
        }
        
        // Update chatbot status
        function updateChatbotStatus(status) {
            const statusElement = document.getElementById('chatbotStatus');
            statusElement.textContent = status;
        }
        
        // Scroll to bottom of chat
        function scrollToBottom() {
            const messagesContainer = document.getElementById('chatbotMessages');
            messagesContainer.scrollTop = messagesContainer.scrollHeight;
        }
        
        // Save chat history
        function saveChatHistory() {
            localStorage.setItem('jugaadChatHistory', JSON.stringify(chatHistory.slice(-50))); // Keep last 50 messages
        }
        
        // Display chat history
        function displayChatHistory() {
            const messagesContainer = document.getElementById('chatbotMessages');
            // Clear existing messages except welcome message
            const welcomeMessage = messagesContainer.querySelector('.bot-message');
            messagesContainer.innerHTML = '';
            if (welcomeMessage) {
                messagesContainer.appendChild(welcomeMessage);
            }
            
            // Display recent history
            chatHistory.slice(-10).forEach(item => {
                if (item.type === 'user') {
                    addUserMessage(item.message);
                } else {
                    addBotMessage(item.message, item.actions || []);
                }
            });
        }
        
        // Initialize chatbot when page loads
        document.addEventListener('DOMContentLoaded', function() {
            initializeChatbot();
            
            // Load voices for speech synthesis
            if ('speechSynthesis' in window) {
                speechSynthesis.onvoiceschanged = function() {
                    // Voices loaded
                };
            }
        });
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'96f0ac67a1e20028',t:'MTc1NTE3NjgyOC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
