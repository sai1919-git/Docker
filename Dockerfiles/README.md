## Dockerfile
   A Dockerfile is a text file that contains instructions to build a Docker image.
    
   example Dockerfile
  ```bash
  FROM python:3.10
  WORKDIR /app
  COPY . .
  RUN pip install flask
  EXPOSE 5000
  CMD ["python", "app.py"]
  ```
  FROM : specifies the base image 
  WORKDIR /app : setting a directory inside that container 
  copy : copies files from source into destination
  RUN  : executes the commands during image build
  EXPOSE : post that container listens on
  CMD [ ..]: When the container starts, run python app.py
  