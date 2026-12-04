# Etapa 1: Construir los archivos estáticos (dist)
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
# Si usas Vite, asegúrate de pasar la URL de tu API en producción:
ARG VITE_API_URL=https://go-login.duckdns.org/api
ENV VITE_API_URL=$VITE_API_URL
RUN npm run build
# Etapa 2: Servir con Nginx ligero
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
# Redirige rutas internas (React Router / Vue Router) al index.html
RUN printf 'server {\n listen 80;\n location / {\n root /usr/share/nginx/html;\n index index.html;\n try_files $uri $uri/ /index.html;\n }\n}\n' > /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
