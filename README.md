# Project Responsive Web Design using Bootstrap
## Date: 2026-12-03  |  REG NO: 26015012

## AIM:
To create a simplified clone of Dribbble (https://dribbble.com/) landing page.


## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Set up the DRIBBLE responsive Bootstrap project in the local repository.

### Step 3:
Create the main HTML page for the portfolio discovery website.

### Step 4:
Insert Bootstrap 5.3, Bootstrap Icons and the required Bootstrap components.

### Step 5:
Create index.html and include the responsive navigation, hero, gallery, modals and footer.

### Step 6:
Test the website locally and publish the completed project to the forked GitHub repository.

## PROGRAM :

Path: index.html

``html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="DRIBBLE is a creative portfolio discovery showcase for designers and artists.">
  <title>DRIBBLE - Discover Creative Work</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css" rel="stylesheet">
</head>
<body class="bg-light">
  <header>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark border-bottom border-warning border-3 sticky-top" aria-label="Primary navigation">
      <div class="container">
        <a class="navbar-brand fw-bold fs-3" href="#top" aria-label="DRIBBLE home">
          DRIBB<span class="text-warning">LE</span>
        </a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#mainNavigation" aria-controls="mainNavigation" aria-expanded="false" aria-label="Toggle navigation">
          <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="mainNavigation">
          <ul class="navbar-nav mx-auto mb-2 mb-lg-0">
            <li class="nav-item"><a class="nav-link active" aria-current="page" href="#explore">Explore</a></li>
            <li class="nav-item"><a class="nav-link" href="#search">Search</a></li>
          </ul>
          <div class="d-flex gap-2">
            <button class="btn btn-outline-light" type="button" data-bs-toggle="modal" data-bs-target="#loginModal">Sign In</button>
            <button class="btn btn-warning fw-semibold" type="button" data-bs-toggle="modal" data-bs-target="#signupModal">Join Free</button>
          </div>
        </div>
      </div>
    </nav>
  </header>

  <main id="top">
    <section class="bg-dark text-white py-5 border-bottom border-warning border-3" aria-labelledby="hero-heading">
      <div class="container">
        <div class="row align-items-center g-5">
          <div class="col-lg-6">
            <span class="badge rounded-pill text-bg-warning text-dark mb-3">Creative work, curated daily</span>
            <h1 id="hero-heading" class="display-3 fw-bold mb-4">Discover design worth sharing.</h1>
            <p class="lead text-white-50 mb-4">Explore standout portfolios, fresh visual ideas and inspiring work from independent creators around the world.</p>
            <form id="search" class="mb-4" role="search" aria-label="Search creative work">
              <label class="visually-hidden" for="searchInput">Search projects</label>
              <div class="input-group input-group-lg">
                <input id="searchInput" type="search" class="form-control" placeholder="Search projects or creators">
                <button class="btn btn-warning" type="button" aria-label="Search"><i class="bi bi-search"></i></button>
              </div>
            </form>
            <div class="d-flex flex-wrap gap-2">
              <a class="btn btn-warning btn-lg fw-semibold" href="#explore">Explore Designs</a>
              <button class="btn btn-outline-light btn-lg" type="button">Join Community</button>
              <a class="btn btn-link text-white text-decoration-none btn-lg" href="#categories">Learn More <i class="bi bi-arrow-down"></i></a>
            </div>
          </div>
          <div class="col-lg-6">
            <div class="card border-0 shadow-lg">
              <img src="https://images.unsplash.com/photo-1558655146-d09347e92766?auto=format&amp;fit=crop&amp;w=1200&amp;q=85" class="card-img-top" alt="Creative interface design displayed on a desk">
              <div class="card-body bg-warning text-dark d-flex justify-content-between align-items-center">
                <div>
                  <p class="small mb-1 fw-semibold">FEATURED PROJECT</p>
                  <h2 class="h5 mb-0">Future of Digital Brands</h2>
                </div>
                <span><i class="bi bi-heart-fill"></i> 4.8k</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="categories" class="py-4 bg-white border-bottom" aria-labelledby="category-heading">
      <div class="container">
        <h2 id="category-heading" class="h5 fw-bold mb-3">Browse categories</h2>
        <div class="d-flex flex-wrap gap-2" role="group" aria-label="Artwork categories">
          <button class="btn btn-dark btn-sm active" type="button">All Work</button>
          <button class="btn btn-outline-dark btn-sm" type="button">UI/UX</button>
          <button class="btn btn-outline-dark btn-sm" type="button">Web Design</button>
          <button class="btn btn-outline-dark btn-sm" type="button">Illustration</button>
          <button class="btn btn-outline-dark btn-sm" type="button">Branding</button>
          <button class="btn btn-outline-dark btn-sm" type="button">Typography</button>
          <button class="btn btn-outline-dark btn-sm" type="button">Photography</button>
          <button class="btn btn-outline-dark btn-sm" type="button">Animation</button>
          <button class="btn btn-outline-dark btn-sm" type="button">Graphic Design</button>
        </div>
      </div>
    </section>

    <section id="explore" class="py-5" aria-labelledby="gallery-heading">
      <div class="container">
        <div class="d-flex flex-column flex-md-row justify-content-between align-items-md-end gap-3 mb-4">
          <div>
            <p class="text-warning-emphasis fw-bold mb-1">CURATED DAILY</p>
            <h2 id="gallery-heading" class="display-6 fw-bold mb-0">Explore inspiring work</h2>
          </div>
          <div class="dropdown">
            <button class="btn btn-outline-dark dropdown-toggle" type="button" data-bs-toggle="dropdown" aria-expanded="false">
              Sort: Popular
            </button>
            <ul class="dropdown-menu dropdown-menu-end">
              <li><button class="dropdown-item active" type="button">Popular</button></li>
              <li><button class="dropdown-item" type="button">Newest</button></li>
              <li><button class="dropdown-item" type="button">Most Viewed</button></li>
            </ul>
          </div>
        </div>

        <div class="row g-3 g-md-4" id="gallery">
          <article class="col-6 col-md-3 col-xl-2">
            <div class="card h-100 border-0 shadow-sm">
              <button class="btn border-0 p-0 text-start" type="button" data-bs-toggle="modal" data-bs-target="#artworkModal1" aria-label="View Monochrome Identity details">
                <img src="https://images.unsplash.com/photo-1626785774573-4b799315345d?auto=format&amp;fit=crop&amp;w=700&amp;q=80" class="card-img-top" alt="Bold black and cream brand identity artwork">
              </button>
              <div class="card-body px-2 pb-2">
                <h3 class="h6 fw-bold mb-1">Monochrome Identity</h3>
                <p class="small text-secondary mb-2">Aisha Studio</p>
                <div class="d-flex justify-content-between small"><span><i class="bi bi-heart-fill text-warning"></i> 2.4k</span><span><i class="bi bi-eye"></i> 18k</span></div>
              </div>
            </div>
          </article>
          <article class="col-6 col-md-3 col-xl-2">
            <div class="card h-100 border-0 shadow-sm">
              <button class="btn border-0 p-0 text-start" type="button" data-bs-toggle="modal" data-bs-target="#artworkModal2" aria-label="View Wander Mobile App details">
                <img src="https://images.unsplash.com/photo-1559028012-481c04fa702d?auto=format&amp;fit=crop&amp;w=700&amp;q=80" class="card-img-top" alt="Mobile app interface design on a light background">
              </button>
              <div class="card-body px-2 pb-2">
                <h3 class="h6 fw-bold mb-1">Wander Mobile App</h3>
                <p class="small text-secondary mb-2">North &amp; Co.</p>
                <div class="d-flex justify-content-between small"><span><i class="bi bi-heart-fill text-warning"></i> 3.1k</span><span><i class="bi bi-eye"></i> 21k</span></div>
              </div>
            </div>
          </article>
          <article class="col-6 col-md-3 col-xl-2">
            <div class="card h-100 border-0 shadow-sm">
              <button class="btn border-0 p-0 text-start" type="button" data-bs-toggle="modal" data-bs-target="#artworkModal3" aria-label="View Editorial Horizons details">
                <img src="https://images.unsplash.com/photo-1547891654-e66ed7ebb968?auto=format&amp;fit=crop&amp;w=700&amp;q=80" class="card-img-top" alt="Modern editorial artwork with expressive typography">
              </button>
              <div class="card-body px-2 pb-2">
                <h3 class="h6 fw-bold mb-1">Editorial Horizons</h3>
                <p class="small text-secondary mb-2">Form Journal</p>
                <div class="d-flex justify-content-between small"><span><i class="bi bi-heart-fill text-warning"></i> 1.9k</span><span><i class="bi bi-eye"></i> 14k</span></div>
              </div>
            </div>
          </article>
          <article class="col-6 col-md-3 col-xl-2">
            <div class="card h-100 border-0 shadow-sm">
              <button class="btn border-0 p-0 text-start" type="button" data-bs-toggle="modal" data-bs-target="#artworkModal4" aria-label="View Terra Visual System details">
                <img src="https://images.unsplash.com/photo-1523726491678-bf852e717f6a?auto=format&amp;fit=crop&amp;w=700&amp;q=80" class="card-img-top" alt="Designer workspace with visual system materials">
              </button>
              <div class="card-body px-2 pb-2">
                <h3 class="h6 fw-bold mb-1">Terra Visual System</h3>
                <p class="small text-secondary mb-2">Theo Martin</p>
                <div class="d-flex justify-content-between small"><span><i class="bi bi-heart-fill text-warning"></i> 2.8k</span><span><i class="bi bi-eye"></i> 17k</span></div>
              </div>
            </div>
          </article>
          <article class="col-6 col-md-3 col-xl-2">
            <div class="card h-100 border-0 shadow-sm">
              <button class="btn border-0 p-0 text-start" type="button" data-bs-toggle="modal" data-bs-target="#artworkModal5" aria-label="View Pixel Festival details">
                <img src="https://images.unsplash.com/photo-1550745165-9bc0b252726f?auto=format&amp;fit=crop&amp;w=700&amp;q=80" class="card-img-top" alt="Retro technology display for a creative festival">
              </button>
              <div class="card-body px-2 pb-2">
                <h3 class="h6 fw-bold mb-1">Pixel Festival</h3>
                <p class="small text-secondary mb-2">Mika Chen</p>
                <div class="d-flex justify-content-between small"><span><i class="bi bi-heart-fill text-warning"></i> 5.2k</span><span><i class="bi bi-eye"></i> 32k</span></div>
              </div>
            </div>
          </article>
          <article class="col-6 col-md-3 col-xl-2">
            <div class="card h-100 border-0 shadow-sm">
              <button class="btn border-0 p-0 text-start" type="button" data-bs-toggle="modal" data-bs-target="#artworkModal6" aria-label="View Shape Language details">
                <img src="https://images.unsplash.com/photo-1558655146-9f40138edfeb?auto=format&amp;fit=crop&amp;w=700&amp;q=80" class="card-img-top" alt="Abstract geometric shapes in a digital artwork">
              </button>
              <div class="card-body px-2 pb-2">
                <h3 class="h6 fw-bold mb-1">Shape Language</h3>
                <p class="small text-secondary mb-2">Studio Parallel</p>
                <div class="d-flex justify-content-between small"><span><i class="bi bi-heart-fill text-warning"></i> 3.6k</span><span><i class="bi bi-eye"></i> 25k</span></div>
              </div>
            </div>
          </article>
          <article class="col-6 col-md-3 col-xl-2">
            <div class="card h-100 border-0 shadow-sm">
              <button class="btn border-0 p-0 text-start" type="button" data-bs-toggle="modal" data-bs-target="#artworkModal7" aria-label="View Kinfolk Objects details">
                <img src="https://images.unsplash.com/photo-1494438639946-1ebd1d20bf85?auto=format&amp;fit=crop&amp;w=700&amp;q=80" class="card-img-top" alt="Curated interior objects for a lifestyle brand">
              </button>
              <div class="card-body px-2 pb-2">
                <h3 class="h6 fw-bold mb-1">Kinfolk Objects</h3>
                <p class="small text-secondary mb-2">Lena Morris</p>
                <div class="d-flex justify-content-between small"><span><i class="bi bi-heart-fill text-warning"></i> 2.2k</span><span><i class="bi bi-eye"></i> 16k</span></div>
              </div>
            </div>
          </article>
          <article class="col-6 col-md-3 col-xl-2">
            <div class="card h-100 border-0 shadow-sm">
              <button class="btn border-0 p-0 text-start" type="button" data-bs-toggle="modal" data-bs-target="#artworkModal8" aria-label="View Analog Notes details">
                <img src="https://images.unsplash.com/photo-1455390582262-044cdead277a?auto=format&amp;fit=crop&amp;w=700&amp;q=80" class="card-img-top" alt="Handwritten creative notes and sketches">
              </button>
              <div class="card-body px-2 pb-2">
                <h3 class="h6 fw-bold mb-1">Analog Notes</h3>
                <p class="small text-secondary mb-2">Paper Trail</p>
                <div class="d-flex justify-content-between small"><span><i class="bi bi-heart-fill text-warning"></i> 1.7k</span><span><i class="bi bi-eye"></i> 12k</span></div>
              </div>
            </div>
          </article>
          <article class="col-6 col-md-3 col-xl-2">
            <div class="card h-100 border-0 shadow-sm">
              <button class="btn border-0 p-0 text-start" type="button" data-bs-toggle="modal" data-bs-target="#artworkModal9" aria-label="View Motion Study 04 details">
                <img src="https://images.unsplash.com/photo-1513364776144-60967b0f800f?auto=format&amp;fit=crop&amp;w=700&amp;q=80" class="card-img-top" alt="Colorful artistic motion painting">
              </button>
              <div class="card-body px-2 pb-2">
                <h3 class="h6 fw-bold mb-1">Motion Study 04</h3>
                <p class="small text-secondary mb-2">Sol Motion</p>
                <div class="d-flex justify-content-between small"><span><i class="bi bi-heart-fill text-warning"></i> 4.4k</span><span><i class="bi bi-eye"></i> 29k</span></div>
              </div>
            </div>
          </article>
          <article class="col-6 col-md-3 col-xl-2">
            <div class="card h-100 border-0 shadow-sm">
              <button class="btn border-0 p-0 text-start" type="button" data-bs-toggle="modal" data-bs-target="#artworkModal10" aria-label="View Nocturne Photography details">
                <img src="https://images.unsplash.com/photo-1519608487953-e999c86e7455?auto=format&amp;fit=crop&amp;w=700&amp;q=80" class="card-img-top" alt="Night photography of a glowing city skyline">
              </button>
              <div class="card-body px-2 pb-2">
                <h3 class="h6 fw-bold mb-1">Nocturne</h3>
                <p class="small text-secondary mb-2">Arun Verma</p>
                <div class="d-flex justify-content-between small"><span><i class="bi bi-heart-fill text-warning"></i> 6.1k</span><span><i class="bi bi-eye"></i> 41k</span></div>
              </div>
            </div>
          </article>
          <article class="col-6 col-md-3 col-xl-2">
            <div class="card h-100 border-0 shadow-sm">
              <button class="btn border-0 p-0 text-start" type="button" data-bs-toggle="modal" data-bs-target="#artworkModal11" aria-label="View Type Forward details">
                <img src="https://images.unsplash.com/photo-1561070791-2526d30994b5?auto=format&amp;fit=crop&amp;w=700&amp;q=80" class="card-img-top" alt="Graphic typography and brand layout samples">
              </button>
              <div class="card-body px-2 pb-2">
                <h3 class="h6 fw-bold mb-1">Type Forward</h3>
                <p class="small text-secondary mb-2">Neue Office</p>
                <div class="d-flex justify-content-between small"><span><i class="bi bi-heart-fill text-warning"></i> 2.9k</span><span><i class="bi bi-eye"></i> 19k</span></div>
              </div>
            </div>
          </article>
          <article class="col-6 col-md-3 col-xl-2">
            <div class="card h-100 border-0 shadow-sm">
              <button class="btn border-0 p-0 text-start" type="button" data-bs-toggle="modal" data-bs-target="#artworkModal12" aria-label="View Organic Forms details">
                <img src="https://images.unsplash.com/photo-1544967082-d9d25d867d66?auto=format&amp;fit=crop&amp;w=700&amp;q=80" class="card-img-top" alt="Organic abstract illustration with warm colors">
              </button>
              <div class="card-body px-2 pb-2">
                <h3 class="h6 fw-bold mb-1">Organic Forms</h3>
                <p class="small text-secondary mb-2">Kite Collective</p>
                <div class="d-flex justify-content-between small"><span><i class="bi bi-heart-fill text-warning"></i> 3.3k</span><span><i class="bi bi-eye"></i> 23k</span></div>
              </div>
            </div>
          </article>
        </div>

        <div class="text-center mt-5">
          <button class="btn btn-dark btn-lg px-5" type="button" data-bs-toggle="collapse" data-bs-target="#moreWork" aria-expanded="false" aria-controls="moreWork">
            Load More
          </button>
        </div>
        <div class="collapse mt-4" id="moreWork">
          <div class="alert alert-warning border-warning mb-0" role="status">
            <i class="bi bi-stars me-2"></i>More curated projects are available in the full DRIBBLE community experience.
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer class="bg-dark text-white py-5 border-top border-warning border-3">
    <div class="container text-center">
      <h2 class="h5 fw-bold mb-3">Follow Us</h2>
      <div class="d-flex justify-content-center gap-3 mb-4" role="group" aria-label="Social media links">
        <a class="btn btn-outline-light rounded-circle" href="#" aria-label="Instagram"><i class="bi bi-instagram"></i></a>
        <a class="btn btn-outline-light rounded-circle" href="#" aria-label="Twitter"><i class="bi bi-twitter-x"></i></a>
        <a class="btn btn-outline-light rounded-circle" href="#" aria-label="Facebook"><i class="bi bi-facebook"></i></a>
        <a class="btn btn-outline-light rounded-circle" href="#" aria-label="LinkedIn"><i class="bi bi-linkedin"></i></a>
      </div>
      <p class="small text-white-50 mb-1">&copy; 2026 DRIBBLE. All rights reserved.</p>
      <p class="small text-warning mb-1">Registered Trademark &trade;</p>
      <p class="small mb-0">Developed by <strong>TARUN K</strong></p>
    </div>
  </footer>

  <div class="modal fade" id="loginModal" tabindex="-1" role="dialog" aria-labelledby="loginModalLabel" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered">
      <div class="modal-content">
        <div class="modal-header border-0">
          <h2 class="modal-title h4" id="loginModalLabel">Sign in to DRIBBLE</h2>
          <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
        </div>
        <div class="modal-body">
          <form>
            <div class="mb-3"><label class="form-label" for="loginEmail">Email address</label><input class="form-control" id="loginEmail" type="email" placeholder="name@example.com"></div>
            <div class="mb-3"><label class="form-label" for="loginPassword">Password</label><input class="form-control" id="loginPassword" type="password" placeholder="Password"></div>
            <button class="btn btn-warning w-100 fw-semibold" type="button">Sign In</button>
          </form>
        </div>
      </div>
    </div>
  </div>

  <div class="modal fade" id="signupModal" tabindex="-1" role="dialog" aria-labelledby="signupModalLabel" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered">
      <div class="modal-content">
        <div class="modal-header border-0">
          <h2 class="modal-title h4" id="signupModalLabel">Join the creative community</h2>
          <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
        </div>
        <div class="modal-body">
          <form>
            <div class="mb-3"><label class="form-label" for="signupName">Name</label><input class="form-control" id="signupName" type="text" placeholder="Your name"></div>
            <div class="mb-3"><label class="form-label" for="signupEmail">Email address</label><input class="form-control" id="signupEmail" type="email" placeholder="name@example.com"></div>
            <button class="btn btn-dark w-100 fw-semibold" type="button">Create Account</button>
          </form>
        </div>
      </div>
    </div>
  </div>

  <div class="modal fade" id="artworkModal1" tabindex="-1" role="dialog" aria-labelledby="artworkModal1Label" aria-hidden="true"><div class="modal-dialog modal-lg modal-dialog-centered"><div class="modal-content"><div class="modal-header"><h2 class="modal-title h5" id="artworkModal1Label">Monochrome Identity</h2><button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button></div><div class="modal-body"><img src="https://images.unsplash.com/photo-1626785774573-4b799315345d?auto=format&amp;fit=crop&amp;w=1000&amp;q=85" class="img-fluid rounded mb-3" alt="Bold black and cream brand identity artwork"><p>A premium monochrome identity system by Aisha Studio, designed for a contemporary culture brand.</p><p class="mb-0"><span class="badge text-bg-dark">Branding</span> <span class="badge text-bg-warning">Identity</span></p></div></div></div></div>
  <div class="modal fade" id="artworkModal2" tabindex="-1" role="dialog" aria-labelledby="artworkModal2Label" aria-hidden="true"><div class="modal-dialog modal-lg modal-dialog-centered"><div class="modal-content"><div class="modal-header"><h2 class="modal-title h5" id="artworkModal2Label">Wander Mobile App</h2><button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button></div><div class="modal-body"><img src="https://images.unsplash.com/photo-1559028012-481c04fa702d?auto=format&amp;fit=crop&amp;w=1000&amp;q=85" class="img-fluid rounded mb-3" alt="Mobile app interface design on a light background"><p>North &amp; Co. presents a calm travel-planning experience with clear routes and intuitive discovery.</p><p class="mb-0"><span class="badge text-bg-dark">UI/UX</span> <span class="badge text-bg-warning">Mobile</span></p></div></div></div></div>
  <div class="modal fade" id="artworkModal3" tabindex="-1" role="dialog" aria-labelledby="artworkModal3Label" aria-hidden="true"><div class="modal-dialog modal-lg modal-dialog-centered"><div class="modal-content"><div class="modal-header"><h2 class="modal-title h5" id="artworkModal3Label">Editorial Horizons</h2><button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button></div><div class="modal-body"><img src="https://images.unsplash.com/photo-1547891654-e66ed7ebb968?auto=format&amp;fit=crop&amp;w=1000&amp;q=85" class="img-fluid rounded mb-3" alt="Modern editorial artwork with expressive typography"><p>Form Journal explores a dynamic editorial grid that gives culture stories room to breathe.</p><p class="mb-0"><span class="badge text-bg-dark">Typography</span> <span class="badge text-bg-warning">Editorial</span></p></div></div></div></div>
  <div class="modal fade" id="artworkModal4" tabindex="-1" role="dialog" aria-labelledby="artworkModal4Label" aria-hidden="true"><div class="modal-dialog modal-lg modal-dialog-centered"><div class="modal-content"><div class="modal-header"><h2 class="modal-title h5" id="artworkModal4Label">Terra Visual System</h2><button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button></div><div class="modal-body"><img src="https://images.unsplash.com/photo-1523726491678-bf852e717f6a?auto=format&amp;fit=crop&amp;w=1000&amp;q=85" class="img-fluid rounded mb-3" alt="Designer workspace with visual system materials"><p>Theo Martin created an adaptable visual language inspired by natural textures and modular forms.</p><p class="mb-0"><span class="badge text-bg-dark">Graphic Design</span> <span class="badge text-bg-warning">System</span></p></div></div></div></div>
  <div class="modal fade" id="artworkModal5" tabindex="-1" role="dialog" aria-labelledby="artworkModal5Label" aria-hidden="true"><div class="modal-dialog modal-lg modal-dialog-centered"><div class="modal-content"><div class="modal-header"><h2 class="modal-title h5" id="artworkModal5Label">Pixel Festival</h2><button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button></div><div class="modal-body"><img src="https://images.unsplash.com/photo-1550745165-9bc0b252726f?auto=format&amp;fit=crop&amp;w=1000&amp;q=85" class="img-fluid rounded mb-3" alt="Retro technology display for a creative festival"><p>Mika Chen blends retro technology cues with playful digital graphics for an energetic festival identity.</p><p class="mb-0"><span class="badge text-bg-dark">Animation</span> <span class="badge text-bg-warning">Event</span></p></div></div></div></div>
  <div class="modal fade" id="artworkModal6" tabindex="-1" role="dialog" aria-labelledby="artworkModal6Label" aria-hidden="true"><div class="modal-dialog modal-lg modal-dialog-centered"><div class="modal-content"><div class="modal-header"><h2 class="modal-title h5" id="artworkModal6Label">Shape Language</h2><button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button></div><div class="modal-body"><img src="https://images.unsplash.com/photo-1558655146-9f40138edfeb?auto=format&amp;fit=crop&amp;w=1000&amp;q=85" class="img-fluid rounded mb-3" alt="Abstract geometric shapes in a digital artwork"><p>Studio Parallel developed a geometric language for a digital arts initiative focused on motion and space.</p><p class="mb-0"><span class="badge text-bg-dark">Illustration</span> <span class="badge text-bg-warning">Abstract</span></p></div></div></div></div>
  <div class="modal fade" id="artworkModal7" tabindex="-1" role="dialog" aria-labelledby="artworkModal7Label" aria-hidden="true"><div class="modal-dialog modal-lg modal-dialog-centered"><div class="modal-content"><div class="modal-header"><h2 class="modal-title h5" id="artworkModal7Label">Kinfolk Objects</h2><button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button></div><div class="modal-body"><img src="https://images.unsplash.com/photo-1494438639946-1ebd1d20bf85?auto=format&amp;fit=crop&amp;w=1000&amp;q=85" class="img-fluid rounded mb-3" alt="Curated interior objects for a lifestyle brand"><p>Lena Morris photographed a tactile collection of objects for an independent lifestyle catalogue.</p><p class="mb-0"><span class="badge text-bg-dark">Photography</span> <span class="badge text-bg-warning">Lifestyle</span></p></div></div></div></div>
  <div class="modal fade" id="artworkModal8" tabindex="-1" role="dialog" aria-labelledby="artworkModal8Label" aria-hidden="true"><div class="modal-dialog modal-lg modal-dialog-centered"><div class="modal-content"><div class="modal-header"><h2 class="modal-title h5" id="artworkModal8Label">Analog Notes</h2><button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button></div><div class="modal-body"><img src="https://images.unsplash.com/photo-1455390582262-044cdead277a?auto=format&amp;fit=crop&amp;w=1000&amp;q=85" class="img-fluid rounded mb-3" alt="Handwritten creative notes and sketches"><p>Paper Trail celebrates the first-draft process with a collection of marks, lists and visual thinking.</p><p class="mb-0"><span class="badge text-bg-dark">Typography</span> <span class="badge text-bg-warning">Handmade</span></p></div></div></div></div>
  <div class="modal fade" id="artworkModal9" tabindex="-1" role="dialog" aria-labelledby="artworkModal9Label" aria-hidden="true"><div class="modal-dialog modal-lg modal-dialog-centered"><div class="modal-content"><div class="modal-header"><h2 class="modal-title h5" id="artworkModal9Label">Motion Study 04</h2><button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button></div><div class="modal-body"><img src="https://images.unsplash.com/photo-1513364776144-60967b0f800f?auto=format&amp;fit=crop&amp;w=1000&amp;q=85" class="img-fluid rounded mb-3" alt="Colorful artistic motion painting"><p>Sol Motion explores rhythm and color through a series of expressive, frame-based studies.</p><p class="mb-0"><span class="badge text-bg-dark">Motion</span> <span class="badge text-bg-warning">Illustration</span></p></div></div></div></div>
  <div class="modal fade" id="artworkModal10" tabindex="-1" role="dialog" aria-labelledby="artworkModal10Label" aria-hidden="true"><div class="modal-dialog modal-lg modal-dialog-centered"><div class="modal-content"><div class="modal-header"><h2 class="modal-title h5" id="artworkModal10Label">Nocturne</h2><button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button></div><div class="modal-body"><img src="https://images.unsplash.com/photo-1519608487953-e999c86e7455?auto=format&amp;fit=crop&amp;w=1000&amp;q=85" class="img-fluid rounded mb-3" alt="Night photography of a glowing city skyline"><p>Arun Verma captures the quiet geometry and atmospheric light of the city after dark.</p><p class="mb-0"><span class="badge text-bg-dark">Photography</span> <span class="badge text-bg-warning">Night</span></p></div></div></div></div>
  <div class="modal fade" id="artworkModal11" tabindex="-1" role="dialog" aria-labelledby="artworkModal11Label" aria-hidden="true"><div class="modal-dialog modal-lg modal-dialog-centered"><div class="modal-content"><div class="modal-header"><h2 class="modal-title h5" id="artworkModal11Label">Type Forward</h2><button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button></div><div class="modal-body"><img src="https://images.unsplash.com/photo-1561070791-2526d30994b5?auto=format&amp;fit=crop&amp;w=1000&amp;q=85" class="img-fluid rounded mb-3" alt="Graphic typography and brand layout samples"><p>Neue Office presents a forward-looking typographic system built for editorial and commercial use.</p><p class="mb-0"><span class="badge text-bg-dark">Typography</span> <span class="badge text-bg-warning">Branding</span></p></div></div></div></div>
  <div class="modal fade" id="artworkModal12" tabindex="-1" role="dialog" aria-labelledby="artworkModal12Label" aria-hidden="true"><div class="modal-dialog modal-lg modal-dialog-centered"><div class="modal-content"><div class="modal-header"><h2 class="modal-title h5" id="artworkModal12Label">Organic Forms</h2><button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button></div><div class="modal-body"><img src="https://images.unsplash.com/photo-1544967082-d9d25d867d66?auto=format&amp;fit=crop&amp;w=1000&amp;q=85" class="img-fluid rounded mb-3" alt="Organic abstract illustration with warm colors"><p>Kite Collective turns soft, irregular forms into a warm abstract identity for cultural events.</p><p class="mb-0"><span class="badge text-bg-dark">Illustration</span> <span class="badge text-bg-warning">Organic</span></p></div></div></div></div>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>

``

## OUTPUT:

### Desktop

![Desktop website screenshot](screenshots/desktop.png)

### Tablet

![Tablet website screenshot](screenshots/tablet.png)

### Mobile

![Mobile website screenshot](screenshots/mobile.png)


## RESULT:
The Project for responsive web design using Bootstrap is completed successfully.
