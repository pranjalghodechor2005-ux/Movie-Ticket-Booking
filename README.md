<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CineMagic - Movie Ticket Booking</title>
    <style>
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #0f0f1a;
            color: #f0f0f0;
            line-height: 1.6;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
       
        header {
            background: linear-gradient(to right, #1a1a2e, #16213e);
            padding: 20px 0;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.5);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .logo h1 {
            font-size: 28px;
            background: linear-gradient(to right, #e94560, #ff7b54);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            font-weight: 700;
        }
        
        .logo i {
            font-size: 28px;
            color: #e94560;
        }
        
        nav ul {
            display: flex;
            list-style: none;
            gap: 25px;
        }
        
        nav a {
            color: #f0f0f0;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
            padding: 5px 10px;
            border-radius: 4px;
            cursor: pointer;
        }
        
        nav a:hover, nav a.active {
            color: #e94560;
            background-color: rgba(233, 69, 96, 0.1);
        }
        
        
        .page {
            display: none;
            animation: fadeIn 0.5s ease-in-out;
        }
        
        .page.active {
            display: block;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
       
        .hero {
            background: linear-gradient(rgba(10, 10, 20, 0.8), rgba(10, 10, 20, 0.9)), 
                        url('https://images.unsplash.com/photo-1489599809505-f2b4eb3eb5d1?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            padding: 80px 0;
            text-align: center;
        }
        
        .hero h2 {
            font-size: 48px;
            margin-bottom: 20px;
            background: linear-gradient(to right, #e94560, #ff7b54);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }
        
        .hero p {
            font-size: 20px;
            max-width: 700px;
            margin: 0 auto 30px;
            color: #d0d0d0;
        }
        
        .btn {
            display: inline-block;
            background: linear-gradient(to right, #e94560, #ff7b54);
            color: white;
            padding: 12px 30px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 600;
            transition: transform 0.3s, box-shadow 0.3s;
            border: none;
            cursor: pointer;
            font-size: 16px;
        }
        
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(233, 69, 96, 0.3);
        }
        
        .btn-secondary {
            background: #2d2d44;
        }
        
       
        .section-title {
            text-align: center;
            margin: 60px 0 40px;
            font-size: 32px;
            position: relative;
        }
        
        .section-title:after {
            content: '';
            display: block;
            width: 80px;
            height: 4px;
            background: linear-gradient(to right, #e94560, #ff7b54);
            margin: 10px auto 0;
            border-radius: 2px;
        }
        
        .movies-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 30px;
            margin-bottom: 60px;
        }
        
        .movie-card {
            background-color: #1a1a2e;
            border-radius: 10px;
            overflow: hidden;
            transition: transform 0.3s, box-shadow 0.3s;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
        }
        
        .movie-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.5);
        }
        
        .movie-poster {
            width: 100%;
            height: 350px;
            object-fit: cover;
        }
        
        .movie-info {
            padding: 20px;
        }
        
        .movie-title {
            font-size: 18px;
            margin-bottom: 10px;
            color: #f0f0f0;
        }
        
        .movie-genre {
            color: #a0a0a0;
            font-size: 14px;
            margin-bottom: 15px;
        }
        
        .movie-rating {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .rating {
            color: #ffc107;
            font-weight: bold;
        }
        
        /* Booking Process */
        .booking-process {
            background-color: #1a1a2e;
            padding: 40px;
            border-radius: 10px;
            margin-bottom: 60px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
        }
        
        .process-steps {
            display: flex;
            justify-content: space-between;
            margin-bottom: 40px;
            position: relative;
        }
        
        .process-steps:before {
            content: '';
            position: absolute;
            top: 20px;
            left: 0;
            right: 0;
            height: 3px;
            background-color: #2d2d44;
            z-index: 1;
        }
        
        .step {
            display: flex;
            flex-direction: column;
            align-items: center;
            position: relative;
            z-index: 2;
        }
        
        .step-number {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background-color: #2d2d44;
            color: #a0a0a0;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            margin-bottom: 10px;
            transition: all 0.3s;
        }
        
        .step.active .step-number {
            background: linear-gradient(to right, #e94560, #ff7b54);
            color: white;
        }
        
        .step-label {
            font-size: 14px;
            color: #a0a0a0;
        }
        
        .step.active .step-label {
            color: #e94560;
        }
        
        .booking-content {
            display: none;
        }
        
        .booking-content.active {
            display: block;
        }
        
        
        .showtimes {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 20px;
        }
        
        .showtime {
            background-color: #2d2d44;
            padding: 15px;
            border-radius: 8px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .showtime:hover {
            background-color: #3d3d5c;
        }
        
        .showtime.selected {
            background: linear-gradient(to right, #e94560, #ff7b54);
        }
        
        /
        .cinema-screen {
            text-align: center;
            margin: 30px 0;
            padding: 10px;
            background-color: #2d2d44;
            border-radius: 5px;
            font-weight: bold;
        }
        
        .seats-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
            margin: 30px 0;
        }
        
        .seat-row {
            display: flex;
            gap: 10px;
        }
        
        .seat {
            width: 30px;
            height: 30px;
            background-color: #2d2d44;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 12px;
        }
        
        .seat.available:hover {
            background-color: #3d3d5c;
        }
        
        .seat.selected {
            background: linear-gradient(to right, #e94560, #ff7b54);
        }
        
        .seat.occupied {
            background-color: #e94560;
            cursor: not-allowed;
        }
        
        .seat.legend {
            width: 20px;
            height: 20px;
            margin-right: 5px;
        }
        
        .seat-legend {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 20px;
        }
        
        .legend-item {
            display: flex;
            align-items: center;
            font-size: 14px;
        }
        
       
        .checkout-summary {
            background-color: #2d2d44;
            padding: 25px;
            border-radius: 10px;
            margin-bottom: 30px;
        }
        
        .summary-item {
            display: flex;
            justify-content: space-between;
            margin-bottom: 15px;
            padding-bottom: 15px;
            border-bottom: 1px solid #3d3d5c;
        }
        
        .summary-total {
            display: flex;
            justify-content: space-between;
            font-weight: bold;
            font-size: 18px;
            margin-top: 10px;
        }
        
        .payment-form {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        .form-group.full-width {
            grid-column: 1 / -1;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
        }
        
        input, select, textarea {
            width: 100%;
            padding: 12px 15px;
            background-color: #2d2d44;
            border: 1px solid #3d3d5c;
            border-radius: 5px;
            color: #f0f0f0;
            font-size: 16px;
        }
        
        input:focus, select:focus, textarea:focus {
            outline: none;
            border-color: #e94560;
        }
        
       
        .theaters-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 30px;
            margin-bottom: 60px;
        }
        
        .theater-card {
            background-color: #1a1a2e;
            border-radius: 10px;
            overflow: hidden;
            transition: transform 0.3s, box-shadow 0.3s;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
        }
        
        .theater-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.4);
        }
        
        .theater-image {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }
        
        .theater-info {
            padding: 20px;
        }
        
        .theater-name {
            font-size: 20px;
            margin-bottom: 10px;
            color: #f0f0f0;
        }
        
        .theater-address {
            color: #a0a0a0;
            margin-bottom: 15px;
        }
        
        .theater-amenities {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 15px;
        }
        
        .amenity {
            background-color: #2d2d44;
            padding: 5px 10px;
            border-radius: 15px;
            font-size: 12px;
        }
        
       
        .offers-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 30px;
            margin-bottom: 60px;
        }
        
        .offer-card {
            background-color: #1a1a2e;
            border-radius: 10px;
            overflow: hidden;
            transition: transform 0.3s, box-shadow 0.3s;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
        }
        
        .offer-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.4);
        }
        
        .offer-image {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }
        
        .offer-info {
            padding: 20px;
        }
        
        .offer-title {
            font-size: 20px;
            margin-bottom: 10px;
            color: #f0f0f0;
        }
        
        .offer-description {
            color: #a0a0a0;
            margin-bottom: 15px;
        }
        
        .offer-code {
            background-color: #2d2d44;
            padding: 10px;
            border-radius: 5px;
            font-family: monospace;
            text-align: center;
            margin-bottom: 15px;
        }
        
        /* Contact Form */
        .contact-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
            margin-bottom: 60px;
        }
        
        .contact-info {
            background-color: #1a1a2e;
            padding: 30px;
            border-radius: 10px;
        }
        
        .contact-info h3 {
            margin-bottom: 20px;
            color: #e94560;
        }
        
        .contact-details {
            margin-bottom: 30px;
        }
        
        .contact-detail {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
        }
        
        .contact-detail i {
            margin-right: 10px;
            color: #e94560;
        }
        
        .contact-form {
            background-color: #1a1a2e;
            padding: 30px;
            border-radius: 10px;
        }
        
       
        .confirmation-container {
            text-align: center;
            padding: 60px 0;
        }
        
        .confirmation-icon {
            font-size: 80px;
            color: #4CAF50;
            margin-bottom: 30px;
        }
        
        .confirmation-details {
            max-width: 600px;
            margin: 0 auto;
            background-color: #1a1a2e;
            padding: 30px;
            border-radius: 10px;
            margin-bottom: 30px;
        }
        
        
        footer {
            background-color: #1a1a2e;
            padding: 40px 0 20px;
            margin-top: 60px;
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 40px;
            margin-bottom: 30px;
        }
        
        .footer-column h3 {
            font-size: 18px;
            margin-bottom: 20px;
            color: #e94560;
        }
        
        .footer-column ul {
            list-style: none;
        }
        
        .footer-column ul li {
            margin-bottom: 10px;
        }
        
        .footer-column a {
            color: #a0a0a0;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-column a:hover {
            color: #e94560;
        }
        
        .social-icons {
            display: flex;
            gap: 15px;
            margin-top: 15px;
        }
        
        .social-icons a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 36px;
            height: 36px;
            background-color: #2d2d44;
            border-radius: 50%;
            transition: all 0.3s;
            text-decoration: none;
            color: #f0f0f0;
        }
        
        .social-icons a:hover {
            background-color: #e94560;
            transform: translateY(-3px);
        }
        
        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid #2d2d44;
            color: #a0a0a0;
            font-size: 14px;
        }
        
       
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                gap: 15px;
            }
            
            .hero h2 {
                font-size: 36px;
            }
            
            .process-steps {
                flex-direction: column;
                gap: 20px;
            }
            
            .process-steps:before {
                display: none;
            }
            
            .payment-form {
                grid-template-columns: 1fr;
            }
            
            .contact-container {
                grid-template-columns: 1fr;
            }
            
            nav ul {
                flex-wrap: wrap;
                justify-content: center;
            }
        }
    </style>
</head>
<body>
   
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <i>🎬</i>
                    <h1>CineMagic</h1>
                </div>
                <nav>
                    <ul>
                        <li><a href="#" class="nav-link active" data-page="home">Home</a></li>
                        <li><a href="#" class="nav-link" data-page="movies">Movies</a></li>
                        <li><a href="#" class="nav-link" data-page="theaters">Theaters</a></li>
                        <li><a href="#" class="nav-link" data-page="offers">Offers</a></li>
                        <li><a href="#" class="nav-link" data-page="contact">Contact</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

   
    <section id="home" class="page active">
       
        <section class="hero">
            <div class="container">
                <h2>Experience Movies Like Never Before</h2>
                <p>Book your tickets for the latest blockbusters in premium theaters with state-of-the-art sound and projection.</p>
                <a href="#" class="btn nav-link" data-page="movies">Book Tickets Now</a>
            </div>
        </section>

       
        <section class="container">
            <h2 class="section-title">Now Showing</h2>
            <div class="movies-grid">
                <!-- Movie 1 -->
                <div class="movie-card">
                    <img src="https://images.unsplash.com/photo-1594909122845-11baa439b7bf?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Movie Poster" class="movie-poster">
                    <div class="movie-info">
                        <h3 class="movie-title">The Last Frontier</h3>
                        <p class="movie-genre">Action, Adventure</p>
                        <div class="movie-rating">
                            <span>2h 15m</span>
                            <span class="rating">★ 8.5/10</span>
                        </div>
                        <a href="#" class="btn nav-link" data-page="booking" style="margin-top: 15px; display: block; text-align: center;">Book Now</a>
                    </div>
                </div>
                
                
                <div class="movie-card">
                    <img src="https://images.unsplash.com/photo-1536440136628-849c177e76a1?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Movie Poster" class="movie-poster">
                    <div class="movie-info">
                        <h3 class="movie-title">Midnight in Paris</h3>
                        <p class="movie-genre">Romance, Drama</p>
                        <div class="movie-rating">
                            <span>1h 58m</span>
                            <span class="rating">★ 7.9/10</span>
                        </div>
                        <a href="#" class="btn nav-link" data-page="booking" style="margin-top: 15px; display: block; text-align: center;">Book Now</a>
                    </div>
                </div>
                
              
                <div class="movie-card">
                    <img src="https://images.unsplash.com/photo-1489599809505-f2b4eb3eb5d1?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Movie Poster" class="movie-poster">
                    <div class="movie-info">
                        <h3 class="movie-title">Cosmic Journey</h3>
                        <p class="movie-genre">Sci-Fi, Thriller</p>
                        <div class="movie-rating">
                            <span>2h 25m</span>
                            <span class="rating">★ 8.7/10</span>
                        </div>
                        <a href="#" class="btn nav-link" data-page="booking" style="margin-top: 15px; display: block; text-align: center;">Book Now</a>
                    </div>
                </div>
                
                
                <div class="movie-card">
                    <img src="https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Movie Poster" class="movie-poster">
                    <div class="movie-info">
                        <h3 class="movie-title">Family Ties</h3>
                        <p class="movie-genre">Comedy, Drama</p>
                        <div class="movie-rating">
                            <span>1h 45m</span>
                            <span class="rating">★ 7.5/10</span>
                        </div>
                        <a href="#" class="btn nav-link" data-page="booking" style="margin-top: 15px; display: block; text-align: center;">Book Now</a>
                    </div>
                </div>
            </div>
            
            <div style="text-align: center;">
                <a href="#" class="btn nav-link" data-page="movies">View All Movies</a>
            </div>
        </section>
    </section>

   
    <section id="movies" class="page">
        <section class="container">
            <h2 class="section-title">All Movies</h2>
            
            <div class="movies-grid">
                
                <div class="movie-card">
                    <img src="https://images.unsplash.com/photo-1594909122845-11baa439b7bf?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Movie Poster" class="movie-poster">
                    <div class="movie-info">
                        <h3 class="movie-title">The Last Frontier</h3>
                        <p class="movie-genre">Action, Adventure</p>
                        <div class="movie-rating">
                            <span>2h 15m</span>
                            <span class="rating">★ 8.5/10</span>
                        </div>
                        <a href="#" class="btn nav-link" data-page="booking" style="margin-top: 15px; display: block; text-align: center;">Book Now</a>
                    </div>
                </div>
                
               
                <div class="movie-card">
                    <img src="https://images.unsplash.com/photo-1536440136628-849c177e76a1?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Movie Poster" class="movie-poster">
                    <div class="movie-info">
                        <h3 class="movie-title">Midnight in Paris</h3>
                        <p class="movie-genre">Romance, Drama</p>
                        <div class="movie-rating">
                            <span>1h 58m</span>
                            <span class="rating">★ 7.9/10</span>
                        </div>
                        <a href="#" class="btn nav-link" data-page="booking" style="margin-top: 15px; display: block; text-align: center;">Book Now</a>
                    </div>
                </div>
                
               
                <div class="movie-card">
                    <img src="https://images.unsplash.com/photo-1489599809505-f2b4eb3eb5d1?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Movie Poster" class="movie-poster">
                    <div class="movie-info">
                        <h3 class="movie-title">Cosmic Journey</h3>
                        <p class="movie-genre">Sci-Fi, Thriller</p>
                        <div class="movie-rating">
                            <span>2h 25m</span>
                            <span class="rating">★ 8.7/10</span>
                        </div>
                        <a href="#" class="btn nav-link" data-page="booking" style="margin-top: 15px; display: block; text-align: center;">Book Now</a>
                    </div>
                </div>
                
                
                <div class="movie-card">
                    <img src="https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Movie Poster" class="movie-poster">
                    <div class="movie-info">
                        <h3 class="movie-title">Family Ties</h3>
                        <p class="movie-genre">Comedy, Drama</p>
                        <div class="movie-rating">
                            <span>1h 45m</span>
                            <span class="rating">★ 7.5/10</span>
                        </div>
                        <a href="#" class="btn nav-link" data-page="booking" style="margin-top: 15px; display: block; text-align: center;">Book Now</a>
                    </div>
                </div>
                
                
                <div class="movie-card">
                    <img src="https://images.unsplash.com/photo-1535016120720-40c646be5580?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Movie Poster" class="movie-poster">
                    <div class="movie-info">
                        <h3 class="movie-title">Ocean's Depth</h3>
                        <p class="movie-genre">Thriller, Mystery</p>
                        <div class="movie-rating">
                            <span>2h 05m</span>
                            <span class="rating">★ 8.2/10</span>
                        </div>
                        <a href="#" class="btn nav-link" data-page="booking" style="margin-top: 15px; display: block; text-align: center;">Book Now</a>
                    </div>
                </div>
                
               
                <div class="movie-card">
                    <img src="https://images.unsplash.com/photo-1551524164-6ca5f7cac6a5?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Movie Poster" class="movie-poster">
                    <div class="movie-info">
                        <h3 class="movie-title">Mountain High</h3>
                        <p class="movie-genre">Adventure, Drama</p>
                        <div class="movie-rating">
                            <span>2h 20m</span>
                            <span class="rating">★ 8.0/10</span>
                        </div>
                        <a href="#" class="btn nav-link" data-page="booking" style="margin-top: 15px; display: block; text-align: center;">Book Now</a>
                    </div>
                </div>
            </div>
        </section>
    </section>

   <!--Theaters-->
    <section id="theaters" class="page">
        <section class="container">
            <h2 class="section-title">Our Theaters</h2>
            
            <div class="theaters-grid">
                
                <div class="theater-card">
                    <img src="https://images.unsplash.com/photo-1489599809505-f2b4eb3eb5d1?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Theater Image" class="theater-image">
                    <div class="theater-info">
                        <h3 class="theater-name">CineMagic Downtown</h3>
                        <p class="theater-address">123 Cinema Street, Downtown</p>
                        <div class="theater-amenities">
                            <span class="amenity">IMAX</span>
                            <span class="amenity">Dolby Atmos</span>
                            <span class="amenity">Recliner Seats</span>
                        </div>
                        <a href="#" class="btn nav-link" data-page="movies" style="display: block; text-align: center;">View Movies</a>
                    </div>
                </div>
                
                
                <div class="theater-card">
                    <img src="https://images.unsplash.com/photo-1535016120720-40c646be5580?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Theater Image" class="theater-image">
                    <div class="theater-info">
                        <h3 class="theater-name">CineMagic Westside</h3>
                        <p class="theater-address">456 Movie Avenue, Westside</p>
                        <div class="theater-amenities">
                            <span class="amenity">4DX</span>
                            <span class="amenity">Dolby Vision</span>
                            <span class="amenity">VIP Lounge</span>
                        </div>
                        <a href="#" class="btn nav-link" data-page="movies" style="display: block; text-align: center;">View Movies</a>
                    </div>
                </div>
                
               
                <div class="theater-card">
                    <img src="https://images.unsplash.com/photo-1551524164-6ca5f7cac6a5?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Theater Image" class="theater-image">
                    <div class="theater-info">
                        <h3 class="theater-name">CineMagic Eastgate</h3>
                        <p class="theater-address">789 Film Boulevard, Eastgate</p>
                        <div class="theater-amenities">
                            <span class="amenity">3D</span>
                            <span class="amenity">Atmos Sound</span>
                            <span class="amenity">Food Court</span>
                        </div>
                        <a href="#" class="btn nav-link" data-page="movies" style="display: block; text-align: center;">View Movies</a>
                    </div>
                </div>
            </div>
        </section>
    </section>

   <!--Offers-->
    <section id="offers" class="page">
        <section class="container">
            <h2 class="section-title">Special Offers</h2>
            
            <div class="offers-grid">
                
                <div class="offer-card">
                    <img src="https://images.unsplash.com/photo-1551524164-6ca5f7cac6a5?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Offer Image" class="offer-image">
                    <div class="offer-info">
                        <h3 class="offer-title">Monday Madness</h3>
                        <p class="offer-description">Get 50% off on all movie tickets every Monday. Perfect for starting your week with entertainment!</p>
                        <div class="offer-code">MON50</div>
                        <a href="#" class="btn nav-link" data-page="movies" style="display: block; text-align: center;">Book Now</a>
                    </div>
                </div>
                
                
                <div class="offer-card">
                    <img src="https://images.unsplash.com/photo-1535016120720-40c646be5580?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Offer Image" class="offer-image">
                    <div class="offer-info">
                        <h3 class="offer-title">Student Special</h3>
                        <p class="offer-description">Students get 30% off on tickets with valid student ID. Available all week long!</p>
                        <div class="offer-code">STU30</div>
                        <a href="#" class="btn nav-link" data-page="movies" style="display: block; text-align: center;">Book Now</a>
                    </div>
                </div>
                
               
                <div class="offer-card">
                    <img src="https://images.unsplash.com/photo-1489599809505-f2b4eb

                                        </div>
                </div>
                
                <!-- Offer 4 -->
                <div class="offer-card">
                    <img src="https://images.unsplash.com/photo-1594909122845-11baa439b7bf?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="Offer Image" class="offer-image">
                    <div class="offer-info">
                        <h3 class="offer-title">Family Package</h3>
                        <p class="offer-description">Buy 3 tickets and get 1 free! Perfect for family movie nights.</p>
                        <div class="offer-code">FAMILY25</div>
                        <a href="#" class="btn nav-link" data-page="movies" style="display: block; text-align: center;">Book Now</a>
                    </div>
                </div>
            </div>
        </section>
    </section>

    <!-- Contact Page -->
    <section id="contact" class="page">
        <section class="container">
            <h2 class="section-title">Contact Us</h2>
            
            <div class="contact-container">
                <div class="contact-info">
                    <h3>Get in Touch</h3>
                    <div class="contact-details">
                        <div class="contact-detail">
                            <i>📍</i>
                            <span>123 Cinema Street, Movie City, MC 12345</span>
                        </div>
                        <div class="contact-detail">
                            <i>📞</i>
                            <span>+1 (555) 123-4567</span>
                        </div>
                        <div class="contact-detail">
                            <i>✉</i>
                            <span>info@cinemagic.com</span>
                        </div>
                        <div class="contact-detail">
                            <i>🕒</i>
                            <span>Open Daily: 10:00 AM - 11:00 PM</span>
                        </div>
                    </div>
                    
                    <h3>Follow Us</h3>
                    <div class="social-icons">
                        <a href="#">Facebook</a>
                        <a href="#">Twitter</a>
                        <a href="#">Instagram</a>
                        <a href="#">YouTube</a>
                    </div>
                </div>
                
                <div class="contact-form">
                    <h3>Send us a Message</h3>
                    <form>
                        <div class="form-group">
                            <label for="name">Your Name</label>
                            <input type="text" id="name" placeholder="Enter your name">
                        </div>
                        
                        <div class="form-group">
                            <label for="email">Email Address</label>
                            <input type="email" id="email" placeholder="Enter your email">
                        </div>
                        
                        <div class="form-group">
                            <label for="subject">Subject</label>
                            <input type="text" id="subject" placeholder="Enter subject">
                        </div>
                        
                        <div class="form-group full-width">
                            <label for="message">Message</label>
                            <textarea id="message" rows="5" placeholder="Enter your message"></textarea>
                        </div>
                        
                        <button type="submit" class="btn">Send Message</button>
                    </form>
                </div>
            </div>
        </section>
    </section>

    
    <section id="booking" class="page">
        <section class="container">
            <h2 class="section-title">Book Your Tickets</h2>
            <div class="booking-process">
                <!-- Process Steps -->
                <div class="process-steps">
                    <div class="step active">
                        <div class="step-number">1</div>
                        <div class="step-label">Select Movie & Showtime</div>
                    </div>
                    <div class="step">
                        <div class="step-number">2</div>
                        <div class="step-label">Choose Seats</div>
                    </div>
                    <div class="step">
                        <div class="step-number">3</div>
                        <div class="step-label">Payment</div>
                    </div>
                    <div class="step">
                        <div class="step-number">4</div>
                        <div class="step-label">Confirmation</div>
                    </div>
                </div>
                
                
                <div class="booking-content active" id="step1">
                    <h3>Select Movie & Showtime</h3>
                    <div class="form-group">
                        <label for="movie-select">Choose a Movie</label>
                        <select id="movie-select">
                            <option value="">Select a movie</option>
                            <option value="1">The Last Frontier</option>
                            <option value="2">Midnight in Paris</option>
                            <option value="3">Cosmic Journey</option>
                            <option value="4">Family Ties</option>
                        </select>
                    </div>
                    
                    <div class="form-group">
                        <label for="theater-select">Choose Theater</label>
                        <select id="theater-select">
                            <option value="">Select a theater</option>
                            <option value="1">CineMagic Downtown</option>
                            <option value="2">CineMagic Westside</option>
                            <option value="3">CineMagic Eastgate</option>
                        </select>
                    </div>
                    
                    <div class="form-group">
                        <label for="date-select">Select Date</label>
                        <input type="date" id="date-select">
                    </div>
                    
                    <div class="form-group">
                        <label>Available Showtimes</label>
                        <div class="showtimes">
                            <div class="showtime">10:00 AM</div>
                            <div class="showtime">1:30 PM</div>
                            <div class="showtime">4:45 PM</div>
                            <div class="showtime">8:00 PM</div>
                            <div class="showtime">10:30 PM</div>
                        </div>
                    </div>
                    
                    <button class="btn" onclick="nextStep(2)">Next: Choose Seats</button>
                </div>
                
               
                <div class="booking-content" id="step2">
                    <h3>Choose Your Seats</h3>
                    <p>Select your preferred seats from the layout below</p>
                    
                    <div class="cinema-screen">SCREEN</div>
                    
                    <div class="seats-container">
                       
                        <div class="seat-row">
                            <div class="seat available">A1</div>
                            <div class="seat available">A2</div>
                            <div class="seat available">A3</div>
                            <div class="seat available">A4</div>
                            <div class="seat available">A5</div>
                            <div class="seat available">A6</div>
                            <div class="seat available">A7</div>
                            <div class="seat available">A8</div>
                        </div>
                        
                       
                        <div class="seat-row">
                            <div class="seat available">B1</div>
                            <div class="seat available">B2</div>
                            <div class="seat occupied">B3</div>
                            <div class="seat occupied">B4</div>
                            <div class="seat available">B5</div>
                            <div class="seat available">B6</div>
                            <div class="seat available">B7</div>
                            <div class="seat available">B8</div>
                        </div>
                        
                        
                        <div class="seat-row">
                            <div class="seat available">C1</div>
                            <div class="seat available">C2</div>
                            <div class="seat available">C3</div>
                            <div class="seat available">C4</div>
                            <div class="seat available">C5</div>
                            <div class="seat available">C6</div>
                            <div class="seat occupied">C7</div>
                            <div class="seat occupied">C8</div>
                        </div>
                        
                       
                        <div class="seat-row">
                            <div class="seat available">D1</div>
                            <div class="seat available">D2</div>
                            <div class="seat available">D3</div>
                            <div class="seat available">D4</div>
                            <div class="seat available">D5</div>
                            <div class="seat available">D6</div>
                            <div class="seat available">D7</div>
                            <div class="seat available">D8</div>
                        </div>
                        
                       
                        <div class="seat-row">
                            <div class="seat available">E1</div>
                            <div class="seat available">E2</div>
                            <div class="seat available">E3</div>
                            <div class="seat available">E4</div>
                            <div class="seat available">E5</div>
                            <div class="seat available">E6</div>
                            <div class="seat available">E7</div>
                            <div class="seat available">E8</div>
                        </div>
                    </div>
                    
                    <div class="seat-legend">
                        <div class="legend-item">
                            <div class="seat legend available"></div>
                            <span>Available</span>
                        </div>
                        <div class="legend-item">
                            <div class="seat legend selected"></div>
                            <span>Selected</span>
                        </div>
                        <div class="legend-item">
                            <div class="seat legend occupied"></div>
                            <span>Occupied</span>
                        </div>
                    </div>
                    
                    <div style="display: flex; gap: 15px; margin-top: 30px;">
                        <button class="btn btn-secondary" onclick="prevStep(1)">Back</button>
                        <button class="btn" onclick="nextStep(3)">Next: Payment</button>
                    </div>
                </div>
                
                
                <div class="booking-content" id="step3">
                    <h3>Complete Your Booking</h3>
                    
                    <div class="checkout-summary">
                        <h4>Order Summary</h4>
                        <div class="summary-item">
                            <span>Movie:</span>
                            <span>The Last Frontier</span>
                        </div>
                        <div class="summary-item">
                            <span>Theater:</span>
                            <span>CineMagic Downtown</span>
                        </div>
                        <div class="summary-item">
                            <span>Date & Time:</span>
                            <span>Today, 8:00 PM</span>
                        </div>
                        <div class="summary-item">
                            <span>Seats:</span>
                            <span>B5, B6</span>
                        </div>
                        <div class="summary-item">
                            <span>Tickets (x2):</span>
                            <span>$24.00</span>
                        </div>
                        <div class="summary-item">
                            <span>Service Fee:</span>
                            <span>$2.50</span>
                        </div>
                        <div class="summary-total">
                            <span>Total:</span>
                            <span>$26.50</span>
                        </div>
                    </div>
                    
                    <h4>Payment Information</h4>
                    <form class="payment-form">
                        <div class="form-group full-width">
                            <label for="card-name">Name on Card</label>
                            <input type="text" id="card-name" placeholder="John Doe">
                        </div>
                        
                        <div class="form-group full-width">
                            <label for="card-number">Card Number</label>
                            <input type="text" id="card-number" placeholder="1234 5678 9012 3456">
                        </div>
                        
                        <div class="form-group">
                            <label for="expiry-date">Expiry Date</label>
                            <input type="text" id="expiry-date" placeholder="MM/YY">
                        </div>
                        
                        <div class="form-group">
                            <label for="cvv">CVV</label>
                            <input type="text" id="cvv" placeholder="123">
                        </div>
                        
                        <div class="form-group full-width">
                            <label for="email">Email Address</label>
                            <input type="email" id="email" placeholder="your@email.com">
                        </div>
                    </form>
                    
                    <div style="display: flex; gap: 15px; margin-top: 30px;">
                        <button class="btn btn-secondary" onclick="prevStep(2)">Back</button>
                        <button class="btn" onclick="nextStep(4)">Confirm Booking</button>
                    </div>
                </div>
                
                <!-- Step 4: Confirmation -->
                <div class="booking-content" id="step4">
                    <div style="text-align: center; padding: 30px 0;">
                        <div class="confirmation-icon">✓</div>
                        <h3>Booking Confirmed!</h3>
                        <p>Your tickets have been successfully booked. A confirmation email has been sent to your email address.</p>
                        
                        <div class="confirmation-details">
                            <h4>Booking Details</h4>
                            <div class="summary-item">
                                <span>Order ID:</span>
                                <span>CM-784592</span>
                            </div>
                            <div class="summary-item">
                                <span>Movie:</span>
                                <span>The Last Frontier</span>
                            </div>
                            <div class="summary-item">
                                <span>Theater:</span>
                                <span>CineMagic Downtown</span>
                            </div>
                            <div class="summary-item">
                                <span>Date & Time:</span>
                                <span>Today, 8:00 PM</span>
                            </div>
                            <div class="summary-item">
                                <span>Seats:</span>
                                <span>B5, B6</span>
                            </div>
                            <div class="summary-total">
                                <span>Total Paid:</span>
                                <span>$26.50</span>
                            </div>
                        </div>
                        
                        <p>Please arrive at least 15 minutes before the showtime.</p>
                        <div style="display: flex; gap: 15px; justify-content: center; margin-top: 30px;">
                            <button class="btn" onclick="resetBooking()">Book Another Movie</button>
                            <button class="btn btn-secondary nav-link" data-page="home">Back to Home</button>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>CineMagic</h3>
                    <p>Your premier destination for movie entertainment with state-of-the-art theaters and exceptional service.</p>
                    <div class="social-icons">
                        <a href="#">f</a>
                        <a href="#">t</a>
                        <a href="#">in</a>
                        <a href="#">ig</a>
                    </div>
                </div>
                
                <div class="footer-column">
                    <h3>Quick Links</h3>
                    <ul>
                        <li><a href="#" class="nav-link" data-page="home">Home</a></li>
                        <li><a href="#" class="nav-link" data-page="movies">Movies</a></li>
                        <li><a href="#" class="nav-link" data-page="theaters">Theaters</a></li>
                        <li><a href="#" class="nav-link" data-page="offers">Offers</a></li>
                        <li><a href="#" class="nav-link" data-page="contact">Contact</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>Contact Us</h3>
                    <ul>
                        <li>123 Cinema Street, Movie City</li>
                        <li>info@cinemagic.com</li>
                        <li>+91 9356219685/8080282215</li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>Newsletter</h3>
                    <p>Subscribe to get special offers and movie updates.</p>
                    <div class="form-group">
                        <input type="email" placeholder="Your email address">
                        <button class="btn" style="margin-top: 10px; width: 100%;">Subscribe</button>
                    </div>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2025 CineMagic. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // Page Navigation
        document.addEventListener('DOMContentLoaded', function() {
            // Set up navigation
            const navLinks = document.querySelectorAll('.nav-link');
            const pages = document.querySelectorAll('.page');
            
            navLinks.forEach(link => {
                link.addEventListener('click', function(e) {
                    e.preventDefault();
                    
                    navLinks.forEach(nav => nav.classList.remove('active'));
                    pages.forEach(page => page.classList.remove('active'));
                    
                    this.classList.add('active');
                    
                    const pageId = this.getAttribute('data-page');
                    document.getElementById(pageId).classList.add('active');
                });
            });
            
            document.querySelectorAll('.seat.available').forEach(seat => {
                seat.addEventListener('click', function() {
                    this.classList.toggle('selected');
                });
            });
            
            document.querySelectorAll('.showtime').forEach(showtime => {
                showtime.addEventListener('click', function() {
                    document.querySelectorAll('.showtime').forEach(st => {
                        st.classList.remove('selected');
                    });
                    this.classList.add('selected');
                });
            });
        });

        // Booking Process Functions
        function nextStep(step) {
            document.querySelectorAll('.booking-content').forEach(content => {
                content.classList.remove('active');
            });
            
            // Show the selected step
            document.getElementById('step' + step).classList.add('active');
            
            document.querySelectorAll('.step').forEach((stepEl, index) => {
                if (index < step) {
                    stepEl.classList.add('active');
                } else {
                    stepEl.classList.remove('active');
                }
            });
        }
        
        function prevStep(step) {
            nextStep(step);
        }
        
        function resetBooking() {
            document.querySelectorAll('.seat.selected').forEach(seat => {
                seat.classList.remove('selected');
            });
            
            document.querySelectorAll('.showtime.selected').forEach(showtime => {
                showtime.classList.remove('selected');
            });
            
            document.getElementById('movie-select').selectedIndex = 0;
            document.getElementById('theater-select').selectedIndex = 0;
            document.getElementById('date-select').value = '';
            
            nextStep(1);
        }
    </script>
</body>
</html>
