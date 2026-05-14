From node:18-alpine

WORKDIR /app

COPY . .

EXPOSE 3000

RUN npm install && npm run build

CMD ["npm", "run", "dev"]
