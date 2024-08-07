```
import random
import requests
import time
from concurrent.futures import ThreadPoolExecutor, as_completed

hostname = '192.168.1.42'
port = 5654

def generate_fake_data(sensor_id):
    return {
        "sensor_id": sensor_id,
        "temperature": round(random.uniform(15.0, 25.0), 2),
        "humidity": round(random.uniform(30.0, 60.0), 2)
    }

def send_to_db(data):
    url = f'http://{hostname}:{port}/db/query'
    query = f'insert into fakedata2 values({data["sensor_id"]}, {data["temperature"]}, {data["humidity"]})'
    response = requests.post(url, data={"q": query})
    
    print(f"Sensor {data['sensor_id']} Command Output:")
    print(response.text)
    
    return data['sensor_id'], response.status_code

def process_sensors():
    with ThreadPoolExecutor(max_workers=100) as executor:
        while True:
            # Prepare all tasks
            futures = [executor.submit(send_to_db, generate_fake_data(sensor_id)) for sensor_id in range(100)]
            
            # Process all results
            for future in as_completed(futures):
                sensor_id, status_code = future.result()
                print(f"Sensor {sensor_id} data sent with status code {status_code}")

            time.sleep(0.1)  # Delay between batches

if __name__ == "__main__":
    process_sensors()
```