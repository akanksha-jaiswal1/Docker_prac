#base image

FROM python:3.9-slim

WORKDIR /app

#copy src code 
COPY . .

#RUN THE BUILD COMMANDS
RUN pip install -r requirements.txt

#expose port 80
EXPOSE 80


#RUN THE APP/ EXPOSE THE APP
CMD ["python", "run.py"]
