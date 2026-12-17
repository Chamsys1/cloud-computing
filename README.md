# Storingsmelder

Een kleine webapp om storingen te melden en af te sluiten, gemaakt met Flask en PostgreSQL. Ze draait op Kubernetes. De image staat op ghcr.io en de manifests in de map k8s.

De applicatie is bereikbaar op **http://storingen.localhost** en **https://storingen.localhost**, via een Ingress en de Ingress controller Traefik.

## Wat je nodig hebt

Een draaiende cluster, kubectl die ermee verbonden is, en Helm.

### Traefik installeren

De Ingress in k8s/ingress.yaml doet niets zonder controller, en Kubernetes levert er geen mee. Traefik hoort bij de cluster en niet bij de applicatie, daarom staat hij niet in de map k8s. Installeer hem een keer per cluster:

```
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm install traefik traefik/traefik --namespace traefik --create-namespace --wait
```

Controleer met kubectl get ingressclass dat er een klasse traefik bestaat. Dat is de naam die in de Ingress staat bij ingressClassName.

### Op kind in plaats van Docker Desktop

Ik werk op Linux met kind. Daar komt poort 80 van je laptop niet vanzelf bij Traefik terecht, want kind heeft geen LoadBalancer. Maak de cluster daarom aan met kind-config.yaml, die poort 80 en 443 doorstuurt naar de NodePorts 30080 en 30443. Installeer Traefik dan met traefik-values.yaml, die hem op die NodePorts zet:

```
kind create cluster --config kind-config.yaml
helm install traefik traefik/traefik --namespace traefik --create-namespace --wait -f traefik-values.yaml
```

Op Docker Desktop heb je die twee bestanden niet nodig.

## Opzetten

Het wachtwoord van de database staat niet in Git. Voor je iets toepast maak je eerst het Secret aan. Er moet een Secret met de naam storingsmelder-secret bestaan, met de sleutel POSTGRES_PASSWORD. Kopieer secret.example.yaml naar k8s/secret.yaml en vul bij POSTGRES_PASSWORD een wachtwoord in. Dat bestand staat in .gitignore en gaat dus nooit mee in Git. Het voorbeeld staat bewust buiten de map k8s, anders wordt het lege wachtwoord mee toegepast.

Zet daarna alles op met:

```
kubectl apply -f k8s/
```

Alles komt in de namespace default. Daarmee komen er een database met een PersistentVolumeClaim, twee exemplaren van de applicatie en een Ingress op storingen.localhost. De applicatie vindt de database via de Service met de naam db.

## Https

De Ingress luistert ook op https met een self-signed certificaat. Dat certificaat staat niet in Git, je maakt het zelf aan voor je k8s/ toepast:

```
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout tls.key -out tls.crt -subj "/CN=storingen.localhost" -addext "subjectAltName=DNS:storingen.localhost"
kubectl create secret tls storingen-tls --cert=tls.crt --key=tls.key
```

tls.key en tls.crt staan in .gitignore. De browser klaagt over het certificaat. Dat klopt: niemand die de browser vertrouwt heeft het ondertekend, en voor storingen.localhost kan ook niemand dat, want die naam bestaat alleen op je eigen machine.

Vergeet je het Secret, dan werkt https nog steeds, maar toont Traefik zijn eigen certificaat (TRAEFIK DEFAULT CERT). Http blijft altijd werken.

## Controleren

Kijk met kubectl get pods of alles draait. Na een halve minuut horen alle pods op Running te staan. Staat de applicatie even op CrashLoopBackOff, dan was de database nog niet klaar. Kubernetes start ze opnieuw tot het lukt.

Met kubectl get ingress zie je de regel voor storingen.localhost.

## Gebruiken

Surf naar http://storingen.localhost om een storing te melden. Op http://storingen.localhost/health hoort PostgreSQL als opslag te staan. Een port-forward is niet meer nodig. Alles op .localhost wijst vanzelf naar je eigen machine, daar hoef je niets voor in te stellen.

Met curl moet je de hostnaam zelf meegeven als je systeem .localhost niet oplost: curl -H "Host: storingen.localhost" http://localhost/health

## Problemen

- **404 page not found**: Traefik heeft geen bruikbare regel. Kijk met kubectl describe ingress storingsmelder of de Service bestaat en of de poort die van de Service is (80), niet die van de container (8000).
- **503 no available server**: de regel klopt, maar er draait geen Pod achter de Service. Kijk met kubectl get pods en kubectl logs.
- **Geen verbinding**: Traefik draait niet. Kijk met kubectl get pods -n traefik.

## Bewijs

In de map bewijs staat de uitvoer van de tests: de Ingress, de applicatie via de hostnaam, het verwijderen van de database-Pod zonder dataverlies, en https.

## Opruimen

Met kubectl delete -f k8s/ is de applicatie weer weg, ook de data. Het Secret storingen-tls staat niet in k8s/ en haal je apart weg met kubectl delete secret storingen-tls. Traefik blijft staan. Die haal je weg met helm uninstall traefik -n traefik.
