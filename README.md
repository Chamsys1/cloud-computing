# Storingsmelder

Een kleine webapp om storingen te melden en af te sluiten, gemaakt met Flask en PostgreSQL. Ze draait op Kubernetes. De image staat op ghcr.io en de manifests in de map k8s.

## Opzetten

Je hebt een draaiende cluster nodig en kubectl die ermee verbonden is. Clone de repo, ga in de map en maak een namespace aan met kubectl create namespace proef.

Het wachtwoord van de database staat niet in Git. Voor je iets toepast maak je eerst het Secret aan. Er moet een Secret met de naam storingsmelder-secret bestaan, met de sleutel POSTGRES_PASSWORD. Kopieer k8s/secret.example.yaml naar k8s/secret.yaml en vul bij POSTGRES_PASSWORD een wachtwoord in. Dat bestand staat in .gitignore en gaat dus nooit mee in Git. Zet daarna alles op met kubectl apply -f k8s/ -n proef.

Daarmee komen er een database en twee exemplaren van de applicatie. De applicatie vindt de database via de Service met de naam db.

## Controleren

Kijk met kubectl get pods -n proef of alles draait. Na een halve minuut horen alle pods op Running te staan. Staat de applicatie even op CrashLoopBackOff, dan was de database nog niet klaar. Kubernetes start ze opnieuw tot het lukt.

## Gebruiken

Start kubectl port-forward service/storingsmelder 8000:80 -n proef en surf naar http://localhost:8000 om een storing te melden. Op http://localhost:8000/health hoort PostgreSQL als opslag te staan.

## Opruimen

Met kubectl delete namespace proef is alles weer weg.
