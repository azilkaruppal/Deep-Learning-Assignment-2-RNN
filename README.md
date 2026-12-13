# Deep Learning Assignment 2
## Weather Temperature Prediction Using SimpleRNN

### Objective
To develop a Recurrent Neural Network (RNN) model using SimpleRNN to predict the next day's temperature based on previous weather observations.

### Dataset
**Dataset:** Weather History Dataset (`weatherHistory.csv`)

The dataset contains historical weather observations, including:
- Date and Time
- Temperature (°C)
- Humidity
- Wind Speed (km/h)
- Pressure (millibars)

Hourly weather records are converted into daily average values before training the model.

### Technologies Used
- Python
- Google Colab
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

### Methodology

1. Import the required libraries.
2. Check GPU availability.
3. Load and explore the weather dataset.
4. Convert hourly data into daily averages.
5. Handle missing values.
6. Visualize temperature trends.
7. Normalize data using MinMaxScaler.
8. Create input sequences using the previous 7 days.
9. Split data into training, validation and testing sets.
10. Build a SimpleRNN model.
11. Compile and train the model.
12. Plot training and validation loss.
13. Evaluate the model using RMSE, MAE and R² score.
14. Plot actual vs predicted temperatures.
15. Forecast temperature for the next 7 days.

### Model Architecture

- Input Layer: 7 time steps and 4 features
- SimpleRNN Layer: 64 units
- Dropout Layer: 0.2
- Dense Layer: 1 output neuron

### Model Configuration

- Optimizer: Adam
- Loss Function: Mean Squared Error (MSE)
- Evaluation Metric: Mean Absolute Error (MAE)
- Batch Size: 32
- Maximum Epochs: 100
- Activation Function: Tanh

### Evaluation Metrics

The model performance is evaluated using:

- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² Score (Coefficient of Determination)

### How to Run

1. Download the Jupyter Notebook file.
2. Open Google Colab.
3. Upload the notebook.
4. Enable GPU through Runtime → Change runtime type → GPU (optional).
5. Run all cells in sequence.
6. Upload the `weatherHistory.csv` dataset when prompted.
7. View the generated graphs, evaluation results and temperature forecasts.

### Expected Outputs

- Daily temperature trend graph.
- Training and validation loss graph.
- Actual vs predicted temperature graph.
- RMSE, MAE and R² evaluation results.
- Next 7 days temperature forecast.
- Trained SimpleRNN model.

### Conclusion

This project demonstrates the application of Recurrent Neural Networks for weather temperature prediction. The SimpleRNN model learns patterns from previous weather observations and predicts future temperatures using historical data.
