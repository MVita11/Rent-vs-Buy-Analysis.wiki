# Single-File Python Code

This file contains a single-file implementation of the backend. Once fully functional, the code will be split into modular Python files for better maintainability and scalability.

---

## Explanation

### Features Included:
1. **Flask Backend**:
   - Handles API endpoints for data processing.
   - Integrates with the AI model to generate recommendations.

2. **AI Model**:
   - Uses a trained machine learning model to provide rent vs buy recommendations.

3. **Real-Time API Data Integration**:
   - Includes functionality to fetch data from external APIs (e.g., ONS API).

4. **Visualization Placeholder**:
   - Outputs will eventually include visualizations and reports.

---

## Code

```python
from flask import Flask, request, jsonify
import pickle
import numpy as np

app = Flask(__name__)

# Load the trained AI model
with open('model.pkl', 'rb') as f:
    model = pickle.load(f)

@app.route('/api/process', methods=['POST'])
def process_data():
    data = request.json
    if not data:
        return jsonify({"error": "No data provided"}), 400
    
    # Extract user inputs
    income = data.get("income", 0)
    savings = data.get("savings", 0)
    data_to_predict = np.array([[income, savings]])
    prediction = model.predict(data_to_predict)[0]
    recommendation = "Buy" if prediction > 0.5 else "Rent"

    return jsonify({"recommendation": recommendation})

if __name__ == '__main__':
    app.run(debug=True)
```

---

## Splitting the Code

Once the backend is fully functional, the code will be split into separate files for modularity and scalability. Below is an example of the planned structure and how each file will be used:

### Planned File Structure

```
project/
├── app/
│   ├── __init__.py          # Initializes the Flask app
│   ├── routes.py            # Contains API endpoints
│   ├── models.py            # Loads and uses the AI model
│   ├── data_fetcher.py      # Handles real-time data fetching from APIs
│   ├── utils.py             # Utility functions for data validation, preprocessing
│   ├── tests/               # Test scripts for all modules
```

---

### Explanation of Each File

#### **`__init__.py`**:
   - Initializes the Flask application.
   - Registers routes and configures the application.

   Example Code:
   ```python
   from flask import Flask

   app = Flask(__name__)

   from .routes import api_blueprint
   app.register_blueprint(api_blueprint)

   if __name__ == '__main__':
       app.run(debug=True)
   ```

#### **`routes.py`**:
   - Contains all the API endpoints for the backend.
   - Manages requests and responses.

   Example Code:
   ```python
   from flask import Blueprint, request, jsonify
   from .models import generate_recommendation

   api_blueprint = Blueprint('api', __name__)

   @api_blueprint.route('/api/process', methods=['POST'])
   def process_data():
       data = request.json
       if not data:
           return jsonify({"error": "No data provided"}), 400
       
       income = data.get("income", 0)
       savings = data.get("savings", 0)
       recommendation = generate_recommendation(income, savings)

       return jsonify({"recommendation": recommendation})
   ```

#### **`models.py`**:
   - Handles AI model loading, training, and prediction logic.

   Example Code:
   ```python
   import pickle
   import numpy as np

   # Load the trained model
   with open('model.pkl', 'rb') as f:
       model = pickle.load(f)

   def generate_recommendation(income, savings):
       data = np.array([[income, savings]])
       prediction = model.predict(data)[0]
       return "Buy" if prediction > 0.5 else "Rent"
   ```

#### **`data_fetcher.py`**:
   - Integrates with external APIs (e.g., ONS API) to fetch real-time market data.

   Example Code:
   ```python
   import requests

   def fetch_real_time_data(region):
       url = f"https://api.ons.gov.uk/{region}/data"
       response = requests.get(url)
       if response.status_code == 200:
           return response.json()
       else:
           return {"error": "Failed to fetch data"}
   ```

#### **`utils.py`**:
   - Includes helper functions for data validation, preprocessing, and formatting.

   Example Code:
   ```python
   def validate_input(data):
       required_fields = ["income", "savings"]
       for field in required_fields:
           if field not in data:
               return False, f"Missing field: {field}"
       return True, "Valid input"
   ```

#### **Tests Folder** (`tests/`):
   - Contains unit tests for all modules.
   - Ensures robustness and prevents regressions.

---

## Why Split the Code?

1. **Maintainability**:
   - Smaller, focused files make it easier to debug and update.
2. **Scalability**:
   - Easier to add new features or modules.
3. **Testing**:
   - Each component can be tested independently.

This modular structure ensures the system is clean, efficient, and scalable.

---

