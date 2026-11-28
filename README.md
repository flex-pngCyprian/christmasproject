# Christmas fun facts

Static site served by nginx in Docker.

    docker compose up --build -d     # then open http://localhost:8080
    # or without compose:
    docker build -t christmas-site .
    docker run -d -p 8080:8080 christmas-site

Edit `index.html` and rebuild to change the facts.
