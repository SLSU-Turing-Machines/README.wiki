<html>
<body>
<hr>
<h2>Deployment</h2>
<p>Buoy's server-side code runs inside a <strong>Docker container</strong> hosted on a dedicated machine. This containerized approach ensures portability, consistency, and scalability. While the current deployment is on a self-managed host, you can also deploy it to any service that supports modern Docker images—such as AWS ECS, Google Cloud Run, Azure Container Apps, or even lightweight servers like CapRover or Fly.io.</p>
<hr>
<h3>Requirements</h3>
<ul>
<li>
<p>Docker installed on your local or development machine.</p>
</li>
<li>
<p>A <a href="https://hub.docker.com/">Docker Hub</a> account or any compatible container registry.</p>
</li>
<li>
<p>Access to a deployment host that supports Docker.</p>
</li>
</ul>
<hr>
<h3>Step-by-Step: Build and Deploy</h3>
<h4>1. Install Docker CLI</h4>
<p>Make sure Docker is installed and running on your machine. You can verify with:</p>
<pre><code class="language-bash">docker --version
</code></pre>
<h4>2. Build the Docker Image</h4>
<p>Navigate to the directory where your <code inline="">Dockerfile</code> is located, then run:</p>
<pre><code class="language-bash">docker build -t python-buoy .
</code></pre>
<p>This creates a local Docker image tagged as <code inline="">python-buoy</code>.</p>
<h4>3. Tag the Image for Upload</h4>
<p>Replace <code inline="">your_dockerhub_name</code> with your actual Docker Hub username:</p>
<pre><code class="language-bash">docker tag python-buoy your_dockerhub_name/buoy:v1.0
</code></pre>
<h4>4. Push to Docker Hub</h4>
<p>Login (if not already logged in) and push the image:</p>
<pre><code class="language-bash">docker login
docker push your_dockerhub_name/buoy:v1.0
</code></pre>
<p>This makes the image publicly (or privately) accessible from your Docker Hub repository.</p>
<hr>
<h3>Step-by-Step: Deploy to Production Host</h3>
<p>On the host machine (e.g., VPS, cloud VM, or Docker-ready server), pull and run the container:</p>
<h4>1. Pull the Image</h4>
<pre><code class="language-bash">docker pull your_dockerhub_name/buoy:v1.0
</code></pre>
<h4>2. Run the Container</h4>
<pre><code class="language-bash">docker run -d \
  --restart unless-stopped \
  --name buoy \
  -p 8050:8050 \
  your_dockerhub_name/buoy:v1.0
</code></pre>
<h4>Explanation of Flags:</h4>

Flag | Description
-- | --
-d | Run container in detached mode (background)
--restart unless-stopped | Auto-restarts the container on failure or system reboot
--name buoy | Assigns a friendly name to the container
-p 8050:8050 | Maps host port 8050 to container port 8050
your_dockerhub_name/buoy:v1.0 | Image name pulled from Docker Hub


<h4>Sample Output (from container logs):</h4>
<pre><code class="language-bash">Starting server...
API keys: {'admin': 'aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee'}
 * Serving Flask app 'app'
 * Debug mode: off
INFO:werkzeug:WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.       
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:8050
 * Running on http://192.168.1.10:8050
INFO:werkzeug:Press CTRL+C to quit
</code></pre>
<p>Your Flask-based phishing detection API is now live and accessible via <code inline="">http://&lt;your-server-ip&gt;:8050/buoy</code>.</p>
<hr>
<h3>Optional: Monitor and Logs</h3>
<p>To view logs:</p>
<pre><code class="language-bash">docker logs -f buoy
</code></pre>
<p>To stop the container:</p>
<pre><code class="language-bash">docker stop buoy
</code></pre>
<p>To restart it:</p>
<pre><code class="language-bash">docker start buoy
</code></pre>
<p>To remove it:</p>
<pre><code class="language-bash">docker rm -f buoy
</code></pre>
<hr>

</body>
</html>