# Étape 1 : Builder l’application React
FROM node:22-alpine3.21 AS builder

WORKDIR /app

# Copier les fichiers de dépendances
COPY package.json package-lock.json ./

# Installer les dépendances
RUN npm ci

# Copier tout le reste du projet
COPY . .

# Construire l’application React
RUN npm run build


# Étape 2 : Servir avec Nginx
FROM nginx:alpine

# Copier la configuration Nginx personnalisée
COPY nginx/default.conf /etc/nginx/conf.d/default.conf

# Copier le dossier de build généré par React
COPY --from=builder /app/build /usr/share/nginx/html

# Exposer le port 80
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
