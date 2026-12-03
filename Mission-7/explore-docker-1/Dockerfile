# This is image file 
FROM  node:20-alpine
# define where make a docker file
WORKDIR /user/src/app
# Copy Package.json file
COPY package.json package-lock.json * ./

# npm install
RUN npm install --production

# Sob code copy kore workdir directory te rakbe
COPY . .

# Run project in 5000
EXPOSE 5000
CMD [ "node", "index.js" ]