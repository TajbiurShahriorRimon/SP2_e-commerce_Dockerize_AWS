FROM node:18-slim

WORKDIR /app

COPY package.json .

# Add the flag to bypass strict peer dependency collisions
RUN npm install --legacy-peer-deps

COPY . .

EXPOSE 3000

CMD ["npm", "run", "start"]

#CMD [ "npm", "run", "dev" ]

#CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]