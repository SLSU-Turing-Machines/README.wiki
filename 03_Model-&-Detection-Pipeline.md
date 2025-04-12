<html>
<body>
<hr>
<h1>Phishing Detection Model Documentation</h1>
<h2>Overview</h2>
![Buoy-Model drawio](https://github.com/user-attachments/assets/57736014-c091-405a-becc-7c34cbea9af5)

<p>This phishing detection system is designed using a <strong>stacked ensemble learning architecture</strong> that integrates the strengths of multiple models to enhance detection accuracy. The framework is composed of:</p>
<ul>
<li>
<p>A <strong>CNN-LSTM neural network</strong> for learning structural patterns from HTML features.</p>
</li>
<li>
<p>An <strong>Isolation Forest model</strong> to detect anomalous behaviors based on URL characteristics.</p>
</li>
<li>
<p>An <strong>XGBoost classifier</strong> to serve as the final decision-maker, combining both deep and traditional model outputs.</p>
</li>
</ul>
<hr>
<h2>Dataset Preparation</h2>
<p>To build a robust model, datasets from multiple open-source repositories were merged. The final dataset was balanced by sampling an equal number of phishing and legitimate entries (2,000 each), resulting in 4,000 total instances.</p>
<p>The target variable is <code inline="">Phishing</code>, where:</p>
<ul>
<li>
<p><code inline="">1</code> indicates a phishing website</p>
</li>
<li>
<p><code inline="">0</code> indicates a legitimate website</p>
</li>
</ul>
<hr>
<h2>Feature Engineering</h2>
<h3>URL Features</h3>
<p>A set of structural and statistical characteristics extracted from the website URLs, including:</p>
<ul>
<li>
<p><code inline="">has_ip</code>: Binary flag indicating whether the URL contains an IP address.</p>
</li>
<li>
<p><code inline="">url_length</code>: Total length of the URL string.</p>
</li>
<li>
<p><code inline="">url_entropy</code>: Measures randomness in the URL string.</p>
</li>
<li>
<p><code inline="">has_https</code>: Boolean indicating the use of HTTPS.</p>
</li>
<li>
<p><code inline="">url_tokens_0</code> to <code inline="">url_tokens_2</code>: Tokenized segments of the URL.</p>
</li>
<li>
<p><code inline="">hostname_tokens_0</code> to <code inline="">hostname_tokens_2</code>: Extracted parts of the domain.</p>
</li>
<li>
<p><code inline="">certificate_tokens_0</code>: Encoded SSL certificate attributes.</p>
</li>
<li>
<p><code inline="">sensitive_word</code>: Flag for suspicious words (e.g., "secure", "login").</p>
</li>
<li>
<p><code inline="">ratio_char_digit</code>: Ratio of characters to digits in the URL.</p>
</li>
</ul>
<p>These features are used in both the Isolation Forest and XGBoost classifiers.</p>
<h3>HTML Features</h3>
<p>A simplified representation of a website’s HTML content derived from the presence of specific tokens:</p>
<ul>
<li>
<p><code inline="">html_tokens_0</code> to <code inline="">html_tokens_5</code>: First six extracted tokens from raw HTML, quantifying the structure.</p>
</li>
<li>
<p>Indicators for presence of:</p>
<ul>
<li>
<p><code inline="">&lt;script&gt;</code>, <code inline="">&lt;form&gt;</code>, and <code inline="">&lt;iframe&gt;</code> elements</p>
</li>
<li>
<p>External resources and favicon references</p>
</li>
<li>
<p>HTTP POST requests</p>
</li>
</ul>
</li>
</ul>
<p>These features are formatted as time-series data for input to the CNN-LSTM model.</p>
<hr>
<h2>Preprocessing Pipeline</h2>
<ol>
<li>
<p><strong>Feature Standardization</strong><br>
URL features are normalized using <code inline="">StandardScaler</code>.</p>
</li>
<li>
<p><strong>HTML Feature Reshaping</strong><br>
HTML features are reshaped to match the expected input dimensions of the CNN-LSTM network:<br>
<code inline="">(samples, time_steps, features) = (N, 6, 1)</code></p>
</li>
<li>
<p><strong>Train-Test Split</strong><br>
The dataset is divided into 90% training and 10% testing.</p>
</li>
</ol>
<hr>
<h2>Model Architecture</h2>
<h3>1. CNN-LSTM Model</h3>
<p>Processes HTML tokens using convolution and temporal layers to learn hierarchical patterns:</p>
<ul>
<li>
<p>Conv1D → MaxPooling1D → LSTM → Dropout → Dense(sigmoid)</p>
</li>
</ul>
<p>Trained with binary cross-entropy loss and early stopping on validation loss.</p>
<h3>2. Isolation Forest</h3>
<p>Trained on standardized URL features to output anomaly scores. These scores represent how "outlier-like" a sample is.</p>
<h3>3. XGBoost Classifier (Stacked Model)</h3>
<p>The final classifier receives:</p>
<ul>
<li>
<p>Standardized URL features</p>
</li>
<li>
<p>CNN-LSTM output probabilities</p>
</li>
<li>
<p>Isolation Forest anomaly scores</p>
</li>
</ul>
<p>It learns to weight these inputs for optimal phishing prediction.</p>
<hr>
<h2>Evaluation</h2>
<ul>
<li>
<p>Accuracy, precision, recall, and F1-score are calculated using the test set.</p>
</li>
<li>
<p>A confusion matrix and false predictions are visualized for post-analysis.</p>
</li>
<li>
<p>Final model accuracy: <strong>~98%</strong></p>
</li>
</ul>
<hr>

</body>
</html>