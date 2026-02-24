# MLOps Credit Risk Prediction API

A comprehensive MLOps project for credit risk assessment using machine learning, built with FastAPI, MLflow, and Docker.

## 🚀 Features

- **Machine Learning Model**: Random Forest classifier for credit risk prediction
- **Model Tracking**: MLflow integration for experiment tracking and model versioning
- **API Service**: FastAPI-based REST API for real-time predictions
- **Data Versioning**: DVC for data management and versioning
- **CI/CD Pipeline**: GitHub Actions for automated testing and deployment
- **Containerization**: Docker support for easy deployment
- **Testing**: Pytest for unit testing

## 📋 Prerequisites

- Python 3.10+
- Docker (for containerized deployment)
- Git

## 🛠 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/sirishapichuka/mlops-credit-risk.git
   cd mlops-credit-risk
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Pull data (if using DVC)**
   ```bash
   dvc pull
   ```

## 🚀 Usage

### Training the Model

```bash
python src/train.py
```

This will:
- Load the dataset
- Train a Random Forest model
- Log metrics and parameters to MLflow
- Save the model locally

### Running the API

```bash
uvicorn src.app:app --reload
```

The API will be available at `http://localhost:8000`

### API Endpoints

- `GET /`: Health check
- `POST /predict`: Make predictions

#### Prediction Request Example

```json
{
  "age": 35,
  "income": 50000,
  "loan_amount": 200000,
  "credit_score": 750,
  "employment_years": 10,
  "previous_defaults": 0,
  "debt_to_income_ratio": 0.4
}
```

## 🐳 Docker Deployment

1. **Build the image**
   ```bash
   docker build -t credit-risk-api .
   ```

2. **Run the container**
   ```bash
   docker run -p 8000:8000 credit-risk-api
   ```

## 🧪 Testing

Run the test suite:

```bash
python -m pytest
```

## 📊 Project Structure

```
mlops-credit-risk/
├── .github/workflows/     # CI/CD pipelines
├── data/
│   ├── raw/              # Raw data files
│   └── processed/        # Processed data
├── models/               # Trained models
├── src/                  # Source code
│   ├── app.py           # FastAPI application
│   ├── train.py         # Model training script
│   └── data_loader.py   # Data loading utilities
├── tests/                # Unit tests
├── requirements.txt      # Python dependencies
├── Dockerfile           # Docker configuration
└── README.md           # Project documentation
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Sirisha Pichuka**
- GitHub: [@sirishapichuka](https://github.com/sirishapichuka)
- LinkedIn: [Your LinkedIn Profile]

## 🙏 Acknowledgments

- FastAPI for the web framework
- MLflow for model tracking
- DVC for data versioning
- Scikit-learn for machine learning algorithms