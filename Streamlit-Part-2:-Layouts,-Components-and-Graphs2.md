<h1>Streamlit Part 2: Layouts, Components and Graphs</h1>
<p><strong>Gym Geeks: When Iron Pumping Meets Data Crunching</strong></p>
<p><em>On a crisp morning at the local gym, Rick and Chris were lifting weights and discussing the next steps in Rick's Streamlit journey. Amidst the clanking of dumbbells and the hum of treadmills, their conversation delved deeper into the world of Streamlit's UI components. <a href="https://www.notion.so/Part-1-Conversation-about-Streamlit-while-walking-in-the-park-133d6bbdbbea81cf8195c8ccdb1ec17c?pvs=21">Rick and Chris, our favorite tech-obsessed gym rats, were at it again</a>, discussing Streamlit components between sets of bench presses.</em></p>
<p><strong>Rick:</strong> (grunting as he pushes up the barbell) &quot;Hey Chris, remember that Streamlit app <a href="https://www.notion.so/Part-1-Conversation-about-Streamlit-while-walking-in-the-park-133d6bbdbbea81cf8195c8ccdb1ec17c?pvs=21">we talked about last time</a>? I've been thinking...&quot; (Chris gets on the bench and Rick spots him)</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/65913469-18c4-46a6-9302-ae4e3f1c94aa/87d0f436-49f6-4fb6-8241-17b6fbc84694/bench_press.webp" alt="bench_press.webp"></p>
<p><strong>Chris:</strong> (spotting Rick) &quot;Careful with that weight, bro. What's on your mind?&quot;</p>
<p><strong>Rick:</strong> &quot;Hey Chris, I've been digging into Streamlit since our last chat. The basics are great, but I want to make my app more interactive and engaging. Any tips on how to step it up?&quot;</p>
<p><strong>Chris:</strong> &quot;Absolutely! Streamlit has a wealth of UI components that can really bring your app to life. It's like having a Swiss Army knife for app development. I remember like it was our walk in the park and UIs are no walk in the park these days if you know what I mean. You know what I mean&quot;</p>
<p><strong>Rick:</strong> &quot;Yeah Chris.. I know what you mean. That sounds handy. But with so many options, I'm not sure where to start. How do I choose the right components?&quot;</p>
<p><strong>Chris:</strong> &quot;Think of building your app like planning a road trip. You need a map to guide you. Start with the basic components as your foundation, then add input widgets, layouts, and visualizations as needed.&quot;</p>
<p><strong>Rick:</strong> &quot;Good analogy. So, the basic components are my starting point?&quot;</p>
<p><strong>Chris:</strong> &quot;Exactly. They're like the essential items in your travel bag—text elements, headers, and status messages. From there, you can organize your content using layout options.&quot;</p>
<p><strong>Rick:</strong> &quot;I see. And layout options help structure the app?&quot;</p>
<p><strong>Chris:</strong> &quot;Yes, they're like the itinerary for your trip, ensuring everything is in order. You can use columns, tabs, and expanders to make your app user-friendly.&quot;</p>
<p><strong>Rick:</strong> &quot;Got it. What about making the app interactive?&quot;</p>
<p><strong>Chris:</strong> &quot;That's where input widgets come in. They allow users to interact with your app, kind of like stops along your journey where you can explore and engage.&quot;</p>
<p><strong>Rick:</strong> &quot;Nice! And how do I display data in a more visual way?&quot;</p>
<p><strong>Chris:</strong> &quot;You can use charts and media components. They're like the photos you take during your trip, capturing important moments and data in a visual format.&quot;</p>
<p><strong>Rick:</strong> &quot;This is making sense. Any advanced features I should be aware of? I need to track state of some complex interaction and sometimes it seems like what I want to display is just not available in the right component.&quot;</p>
<p><strong>Chris:</strong> &quot;Definitely. Streamlit offers session state management and caching to optimize performance. Plus, you can customize the look and feel with HTML and CSS, adding your personal touch. What do you want to build as your first app?&quot;</p>
<p><strong>Rick:</strong> (setting the bar back on the rack and sitting up) &quot;Well, we've got all these data engineering workflows and ML models, right? But showing them off to the team is always such a pain.&quot;</p>
<p><strong>Chris:</strong> (nodding) &quot;Tell me about it. Last week, I spent more time making slides than actually coding.&quot;</p>
<p><strong>Rick:</strong> (reaching for his water bottle) &quot;Exactly! So I was thinking, what if we could use Streamlit to whip up quick UIs for our projects? You know, something to visualize our data pipelines, showcase our AI experiments...&quot;</p>
<p><strong>Chris:</strong> (eyes lighting up) &quot;Dude, that's brilliant! We could have interactive dashboards up and running in no time. Imagine demoing our latest sentiment analysis model with just a few lines of code!&quot;</p>
<p><strong>Rick:</strong> (grinning) &quot;Right? And we could add some fancy charts to show off our data preprocessing steps. The project managers would love it.&quot;</p>
<p><strong>Chris:</strong> (laughing) &quot;Look at us, talking about data visualization while surrounded by gym bros comparing bicep sizes. We're such nerds. Also, look at this gun show! (Chris does a double bicep pose and kisses his left bicep)&quot;</p>
<p><strong>Rick:</strong> (flexing playfully) &quot;Hey, we're building our mental muscles here. Besides where is the rest of your bicep?&quot;</p>
<p><strong>Chris:</strong> (rolling his eyes) &quot;Alright, Mr. Big Data. You look like Johnny Bravo! Have you heard of leg day? Let's hit the leg press and you can tell me more about these Streamlit components you've been researching. Then we can hit the coffee shop and dive in and make some nice dashboards and visualization of our hard work!&quot;</p>
<p><strong>Rick:</strong> &quot;Absolutely. Let's dive in!&quot;</p>
<p><em>As they moved to the next machine, their conversation drifted from rep counts to component counts, from sets to datasets. Little did they know, their gym session was about to turn into an impromptu coding workshop, proving once again that for Rick and Chris, the line between pumping iron and pushing pixels was delightfully blurred.</em></p>
<p><em>After their invigorating gym session, Rick and Chris headed to the local coffee shop. With laptops out and coffee in hand, they dove deep into the world of Streamlit, their excitement palpable in the cozy atmosphere.</em></p>
<p><strong>Chris:</strong> &quot;Alright, Rick, let's explore some of Streamlit's coolest features. We'll cover everything from basic components to advanced tricks.&quot;</p>
<p><strong>Rick:</strong> &quot;Sounds great! Where do we start?&quot;</p>
<p><strong>Chris:</strong> &quot;Let's begin with the basics and work our way up. We'll cover text elements, layout options, input widgets, charts, and even some advanced components.&quot;</p>
<p><strong>Rick:</strong> &quot;Perfect. I'm ready to learn!&quot;</p>
<p><em>As they typed away, Chris guided Rick through various Streamlit components, explaining each one's purpose and demonstrating its implementation. Their coding session covered:</em></p>
<ol>
<li>Basic Components: Text elements and status indicators</li>
<li>Layout Options: Columns, containers, expanders, and tabs</li>
<li>Input Widgets: Text inputs, numeric inputs, and selection widgets</li>
<li>Charts and Media: Visualizations and embedding images/videos</li>
<li>Advanced Components: Session state, caching, and custom styling</li>
</ol>
<p><em>With each new concept, Rick's eyes lit up, seeing the potential for his own projects. As their coffee cups emptied, their Streamlit knowledge filled up, setting the stage for the detailed exploration that follows in this article.</em></p>
<p><em>With renewed enthusiasm, Rick felt ready to tackle Streamlit's components, confident that his app would soon flex its new muscles. (Be sure to check out <a href="https://www.notion.so/Rick-Hightower-Tech-Leader-fc7bba8f8a0444d99c2c6cd395c27225?pvs=21">part 1 of this article series</a>.)</em></p>
<hr>
<h2>Exploring Streamlit UI Components</h2>
<p>In this installment, we'll delve into the various UI components that Streamlit offers, enhancing your ability to build interactive and engaging web applications. We'll walk through a comprehensive example that demonstrates these components in action.</p>
<h3>Setting Up Your Environment</h3>
<p>Before we start, ensure you have the necessary packages installed.</p>
<pre><code class="language-bash"># Install conda or another python package manage of your choice
brew install conda 

# Create a new conda environment named 'streamlit' with Python 3.12
conda create -n streamlit python=3.12

# Activate the environment
conda activate streamlit

# Install all required packages
pip install streamlit pandas numpy plotly

</code></pre>
<p>This code snippet provides instructions for setting up a Python environment for Streamlit development:</p>
<ol>
<li>Install Conda: Chris recommends Conda as the package manager, which can be installed via Homebrew on macOS. You can also use other package managers to install <a href="https://anaconda.org/anaconda/conda">Conda</a> or download it directly from their website. We opted for <a href="https://docs.anaconda.com/miniconda/">Miniconda</a>, a lightweight distribution of Conda that includes only Python and essential packages, allowing users to create isolated environments and install additional packages as needed.</li>
<li>Create a new Conda environment: This step creates a dedicated environment named 'streamlit' using Python 3.12. This approach allows us to use different versions of Python on the same development machine.</li>
<li>Activate the environment: This command switches to the newly created 'streamlit' environment, allowing us to install packages without affecting our other environments.</li>
<li>Install required packages: Lastly, it uses pip to install Streamlit along with other necessary libraries (pandas, numpy, and plotly). Pip is the package manager used for installing Python modules.</li>
</ol>
<p>These steps ensure a clean, isolated environment for Streamlit development with all the necessary dependencies.</p>
<h3>Running the Application</h3>
<p>Create a new directory for your project and navigate into it:</p>
<pre><code class="language-bash">mkdir streamlit-tutorial
cd streamlit-tutorial

</code></pre>
<p>The full code listing can be found at this <a href="https://www.notion.so/Streamlit-Part-2-136d6bbdbbea802f9231e0a917fe0569?pvs=21">link</a>.</p>
<p>Save the code provided below into a file named <code>streamlit_components_tutorial.py</code>. Then, run the application with:</p>
<pre><code class="language-bash">streamlit run streamlit_components_tutorial.py

</code></pre>
<hr>
<p>The command <code>streamlit run streamlit_components_tutorial.py</code> does the following:</p>
<ul>
<li>Executes the Streamlit application defined in the file <code>streamlit_components_tutorial.py</code></li>
<li>Starts a local web server to host the Streamlit application</li>
<li>Automatically opens a web browser window to display the application</li>
<li>Enables hot-reloading, which means any changes made to the script will automatically update the application in real-time</li>
</ul>
<p>This command is essential for running and testing Streamlit applications during development, allowing you to see your app in action and make iterative improvements.</p>
<p>Streamlit is an open-source Python library designed for creating web applications for data science and machine learning projects. It allows developers to quickly build interactive, data-driven applications with minimal code. Here are some key features of Streamlit:</p>
<ul>
<li>Easy to use: Streamlit's simple API allows developers to create web apps with just a few lines of Python code.</li>
<li>Data-centric: It's specifically designed for data science and machine learning workflows, making it easy to display data, charts, and model results.</li>
<li>Interactive: Streamlit provides various widgets and components for user interaction, allowing for dynamic, responsive applications.</li>
<li>Fast prototyping: It enables rapid development and iteration of data apps, perfect for quick demonstrations or proof-of-concept projects.</li>
<li>Customizable: While simple to start with, Streamlit also offers options for more advanced customization and styling.</li>
<li>Integration: It integrates well with popular data science libraries like Pandas, NumPy, Matplotlib, and Plotly.</li>
</ul>
<p>Streamlit turns data scripts into shareable web apps in minutes, not weeks. It's ideal for data scientists who want to create and share beautiful, custom web apps for machine learning and data science.</p>
<h3>Step-by-Step Guide to Streamlit Components</h3>
<h3>1. Basic Components</h3>
<p>These are the foundational elements for displaying text and messages.</p>
<ul>
<li><strong>Text Elements</strong>: Use <code>st.write()</code>, <code>st.text()</code>, and <code>st.markdown()</code> to display text in various formats.</li>
<li><strong>Status Elements</strong>: Display messages like success, info, warning, and error using <code>st.success()</code>, <code>st.info()</code>, etc.</li>
<li><strong>Progress Indicators</strong>: Show progress bars and spinners to indicate ongoing processes.</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/65913469-18c4-46a6-9302-ae4e3f1c94aa/124e960b-84fb-48d7-8c6a-a2e677e94cb1/image.png" alt="image.png"></p>
<p><em>Example:</em></p>
<pre><code class="language-python">st.header(&quot;Basic Text Components&quot;)

st.subheader(&quot;1. Text Elements&quot;)
st.write(&quot;Basic text using st.write()&quot;)
st.text(&quot;Fixed width text using st.text()&quot;)
st.markdown(&quot;**Markdown** formatting is *supported*&quot;)
st.latex(r&quot;E = mc^2&quot;)
st.code(&quot;print('Hello, World!')&quot;, language='python')

st.subheader(&quot;2. Status Elements&quot;)
st.success(&quot;Success message&quot;)
st.info(&quot;Info message&quot;)
st.warning(&quot;Warning message&quot;)
st.error(&quot;Error message&quot;)

st.subheader(&quot;3. Progress Indicators&quot;)
progress_bar = st.progress(0)
for i in range(100):
    progress_bar.progress(i + 1)

with st.spinner(&quot;Loading...&quot;):
    pass  # Simulating work

</code></pre>
<p>This code snippet showcases the use of basic Streamlit components for displaying text and status indicators:</p>
<ul>
<li><strong>Text Elements:</strong> It demonstrates how to use <code>st.write()</code>, <code>st.text()</code>, and <code>st.markdown()</code> to display text in various formats, including basic text, fixed-width text, and formatted markdown.</li>
<li><strong>Status Elements:</strong> The code exemplifies the use of status messages such as <code>st.success()</code>, <code>st.info()</code>, <code>st.warning()</code>, and <code>st.error()</code> to present different types of notifications.</li>
<li><strong>Progress Indicators:</strong> It illustrates how to create a progress bar using <code>st.progress()</code> and simulate a loading process with <code>st.spinner()</code>.</li>
</ul>
<h3>2. Layout Options</h3>
<p>Organize your app's content with layout components.</p>
<ul>
<li><strong>Columns</strong>: Arrange content side by side.</li>
<li><strong>Containers</strong>: Group related elements together.</li>
<li><strong>Expanders</strong>: Hide and reveal content.</li>
<li><strong>Tabs</strong>: Separate content into different tabs.</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/65913469-18c4-46a6-9302-ae4e3f1c94aa/ea057755-4f0e-411c-9c8d-9fabc5fad4f9/image.png" alt="image.png"></p>
<p><em>Example:</em></p>
<pre><code class="language-python">st.header(&quot;Layout Options&quot;)

st.subheader(&quot;1. Columns&quot;)
col1, col2, col3 = st.columns(3)
with col1:
    st.write(&quot;Column 1&quot;)
    st.button(&quot;Button 1&quot;)
with col2:
    st.write(&quot;Column 2&quot;)
    st.button(&quot;Button 2&quot;)
with col3:
    st.write(&quot;Column 3&quot;)
    st.button(&quot;Button 3&quot;)

st.subheader(&quot;2. Containers&quot;)
with st.container():
    st.write(&quot;This is inside a container&quot;)
    st.button(&quot;Container Button&quot;)

st.subheader(&quot;3. Expanders&quot;)
with st.expander(&quot;Click to expand&quot;):
    st.write(&quot;Hidden content revealed!&quot;)
    st.image(&quot;&lt;https://placehold.co/600x400&gt;&quot;)

st.subheader(&quot;4. Tabs&quot;)
tab1, tab2 = st.tabs([&quot;Tab 1&quot;, &quot;Tab 2&quot;])
with tab1:
    st.write(&quot;Content for tab 1&quot;)
with tab2:
    st.write(&quot;Content for tab 2&quot;)

</code></pre>
<p>This code snippet demonstrates various layout options in Streamlit:</p>
<ul>
<li><strong>Columns:</strong> It creates three columns using <code>st.columns(3)</code>. Each column contains a text label and a button, showcasing how to arrange elements side by side.</li>
<li><strong>Containers:</strong> The code uses <code>st.container()</code> to group related elements together. In this case, it contains a text and a button.</li>
<li><strong>Expanders:</strong> An expandable section is created with <code>st.expander()</code>. When clicked, it reveals hidden content, including text and an image.</li>
<li><strong>Tabs:</strong> The code demonstrates the use of <code>st.tabs()</code> to create two tabs. Each tab contains different content, allowing for organized presentation of information.</li>
</ul>
<p>These layout options help in creating a structured and user-friendly interface for Streamlit applications, enhancing the overall user experience and content organization.</p>
<h3>3. Input Widgets</h3>
<p>Collect user input through interactive widgets.</p>
<ul>
<li><strong>Text Inputs</strong>: Single-line and multi-line text fields.</li>
<li><strong>Numeric Inputs</strong>: Number inputs and sliders.</li>
<li><strong>Selection Widgets</strong>: Dropdowns and multi-select boxes.</li>
<li><strong>Date and Time Inputs</strong>: Pickers for dates and times.</li>
<li><strong>File Uploader</strong>: Allow users to upload files.</li>
<li><strong>Forms</strong>: Group inputs into a form with a submit button.</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/65913469-18c4-46a6-9302-ae4e3f1c94aa/a9171942-a535-4960-ad6a-e81cf029eb45/image.png" alt="image.png"></p>
<p><em>Example:</em></p>
<pre><code class="language-python">st.header(&quot;Input Widgets&quot;)

st.subheader(&quot;1. Text Inputs&quot;)
text_input = st.text_input(&quot;Enter some text&quot;)
text_area = st.text_area(&quot;Multiline text&quot;)

st.subheader(&quot;2. Numeric Inputs&quot;)
number = st.number_input(&quot;Enter a number&quot;, min_value=0, max_value=100)
slider = st.slider(&quot;Select a range&quot;, 0, 100, (25, 75))

st.subheader(&quot;3. Selection Widgets&quot;)
option = st.selectbox(&quot;Choose an option&quot;, [&quot;Option 1&quot;, &quot;Option 2&quot;, &quot;Option 3&quot;])
options = st.multiselect(&quot;Select multiple options&quot;, [&quot;Choice 1&quot;, &quot;Choice 2&quot;, &quot;Choice 3&quot;, &quot;Choice 4&quot;])

st.subheader(&quot;4. Date and Time&quot;)
date = st.date_input(&quot;Select a date&quot;)
time_input = st.time_input(&quot;Set a time&quot;)

st.subheader(&quot;5. File Uploader&quot;)
uploaded_file = st.file_uploader(&quot;Choose a file&quot;)

st.subheader(&quot;6. Forms&quot;)
with st.form(&quot;my_form&quot;):
    name = st.text_input(&quot;Name&quot;)
    age = st.number_input(&quot;Age&quot;, min_value=0)
    submit = st.form_submit_button(&quot;Submit&quot;)
    if submit:
        st.write(f&quot;Submitted: {name}, {age}&quot;)

</code></pre>
<p><em>Remember, collecting user input is crucial for interactive applications, just like proper form is crucial for effective workouts!</em></p>
<p>This code listing demonstrates various Streamlit components for creating interactive web applications. It covers:</p>
<ul>
<li>Basic components like text elements and status indicators</li>
<li>Layout options including columns, containers, expanders, and tabs</li>
<li>Input widgets such as text inputs, numeric inputs, selection widgets, date/time pickers, file uploaders, and forms</li>
<li>Charts and media components for data visualization and displaying images/videos</li>
<li>Advanced components like session state, caching, custom HTML/CSS, and fun elements</li>
</ul>
<p>The code is structured into separate functions for each section, making it easy to understand and maintain. It also includes a main function with a sidebar for navigation between different sections of the tutorial.</p>
<h3>4. Charts and Media</h3>
<p>Visualize data and display media content.</p>
<ul>
<li><strong>Charts</strong>: Line, area, bar charts, and integration with Plotly.</li>
<li><strong>Images</strong>: Display images from URLs or local files.</li>
<li><strong>Videos</strong>: Embed videos into your app.</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/65913469-18c4-46a6-9302-ae4e3f1c94aa/268ce427-95e1-44ca-8010-1663302ef95f/image.png" alt="image.png"></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/65913469-18c4-46a6-9302-ae4e3f1c94aa/4e63fa96-b2da-4c02-84aa-6e4008aec697/image.png" alt="image.png"></p>
<p><em>Example:</em></p>
<pre><code class="language-python">st.header(&quot;Charts and Media&quot;)

chart_data = pd.DataFrame(np.random.randn(20, 3), columns=['A', 'B', 'C'])

st.subheader(&quot;1. Line Chart&quot;)
st.line_chart(chart_data)

st.subheader(&quot;2. Area Chart&quot;)
st.area_chart(chart_data)

st.subheader(&quot;3. Bar Chart&quot;)
st.bar_chart(chart_data)

st.subheader(&quot;4. Plotly Scatter Chart&quot;)
chart_data['size'] = np.abs(chart_data['C']) * 20 + 10
fig = px.scatter(
    chart_data,
    x='A',
    y='B',
    size='size',
    title='Scatter Plot with Varying Point Sizes'
)
st.plotly_chart(fig)

st.subheader(&quot;5. Images&quot;)
st.image(&quot;&lt;https://placehold.co/600x400&gt;&quot;, caption=&quot;Sample Image&quot;)

st.subheader(&quot;6. Video&quot;)
st.video(&quot;&lt;https://www.youtube.com/watch?v=dQw4w9WgXcQ&gt;&quot;)

</code></pre>
<p><em>Pro Tip: Just like how a good playlist can energize your workout, adding media elements can enhance user engagement in your app.</em></p>
<p>This code listing demonstrates various Streamlit components for creating interactive web applications. It covers:</p>
<ul>
<li>Basic components like text elements and status indicators</li>
<li>Layout options including columns, containers, expanders, and tabs</li>
<li>Input widgets such as text inputs, numeric inputs, selection widgets, date/time pickers, file uploaders, and forms</li>
<li>Charts and media components for data visualization and displaying images/videos</li>
<li>Advanced components like session state, caching, custom HTML/CSS, and fun elements</li>
</ul>
<p>The code is structured into separate functions for each section, making it easy to understand and maintain. It also includes a main function with a sidebar for navigation between different sections of the tutorial.</p>
<h3>5. Advanced Components</h3>
<p>Take your app to the next level with advanced features.</p>
<ul>
<li><strong>Session State</strong>: Maintain state between runs.</li>
<li><strong>Caching</strong>: Improve performance by caching expensive computations.</li>
<li><strong>Custom HTML/CSS</strong>: Add custom styling to your app.</li>
<li><strong>Fun Elements</strong>: Add balloons and other playful components.</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/65913469-18c4-46a6-9302-ae4e3f1c94aa/aad0d235-5884-46b6-b10f-a88cad72d762/image.png" alt="image.png"></p>
<p><em>Example:</em></p>
<pre><code class="language-python">st.header(&quot;Advanced Components&quot;)

@st.cache_data
def expensive_computation(a, b):
    return a + b

st.subheader(&quot;1. Session State&quot;)
if 'count' not in st.session_state:
    st.session_state.count = 0

if st.button(&quot;Increment&quot;):
    st.session_state.count += 1

st.write(&quot;Count:&quot;, st.session_state.count)

st.subheader(&quot;2. Cached Computation&quot;)
result = expensive_computation(10, 20)
st.write(&quot;Cached Result:&quot;, result)

st.subheader(&quot;3. Custom HTML/CSS&quot;)
st.markdown(&quot;&quot;&quot;
    &lt;style&gt;
    .custom-text {
        color: red;
        font-size: 20px;
    }
    &lt;/style&gt;
    &lt;p class='custom-text'&gt;Styled text using HTML and CSS!&lt;/p&gt;
&quot;&quot;&quot;, unsafe_allow_html=True)

st.subheader(&quot;4. Fun Elements&quot;)
if st.button(&quot;Celebrate&quot;):
    st.balloons()

</code></pre>
<p><em>Adding a 'Celebrate' button is like giving yourself a high-five after a great workout session!</em></p>
<p>The code listing provided is a comprehensive Streamlit application that demonstrates various UI components and features. Here's a breakdown of its structure and contents:</p>
<ul>
<li>It starts with necessary imports, including Streamlit, Pandas, NumPy, datetime, and Plotly Express.</li>
<li>The <code>main()</code> function serves as the entry point, setting up the app's title and sidebar navigation.</li>
<li>The app is divided into five main sections: Basic Components, Layout, Input Widgets, Charts &amp; Media, and Advanced Components.</li>
<li>Each section is implemented as a separate function (e.g., <code>show_basic_components()</code>, <code>show_layout_options()</code>, etc.).</li>
<li>The code demonstrates a wide range of Streamlit features, including:
<ul>
<li>Text elements and status indicators</li>
<li>Layout options like columns, containers, expanders, and tabs</li>
<li>Various input widgets such as text inputs, numeric inputs, and selection widgets</li>
<li>Data visualization using charts and media display capabilities</li>
<li>Advanced features like session state, caching, and custom HTML/CSS</li>
</ul>
</li>
<li>The structure allows for easy navigation between different sections using the sidebar.</li>
<li>The code is well-organized and modular, making it easy to understand and extend.</li>
</ul>
<p>This comprehensive example serves as an excellent tutorial for developers looking to explore Streamlit's capabilities and build interactive web applications efficiently.</p>
<h3>Full Code Listing</h3>
<p>Here's the complete code for the tutorial app:</p>
<pre><code class="language-python"># streamlit_components_tutorial.py
import streamlit as st
import pandas as pd
import numpy as np
from datetime import datetime, time
import plotly.express as px

def main():
    st.title(&quot;Streamlit UI Components Tutorial&quot;)

    # Sidebar Navigation
    section = st.sidebar.radio(
        &quot;Choose a section&quot;,
        [&quot;Basic Components&quot;, &quot;Layout&quot;, &quot;Input Widgets&quot;, &quot;Charts &amp; Media&quot;, &quot;Advanced Components&quot;]
    )

    if section == &quot;Basic Components&quot;:
        show_basic_components()
    elif section == &quot;Layout&quot;:
        show_layout_options()
    elif section == &quot;Input Widgets&quot;:
        show_input_widgets()
    elif section == &quot;Charts &amp; Media&quot;:
        show_charts_and_media()
    else:
        show_advanced_components()

def show_basic_components():
    st.header(&quot;Basic Text Components&quot;)
    # ... [Code from above]

def show_layout_options():
    st.header(&quot;Layout Options&quot;)
    # ... [Code from above]

def show_input_widgets():
    st.header(&quot;Input Widgets&quot;)
    # ... [Code from above]

def show_charts_and_media():
    st.header(&quot;Charts and Media&quot;)
    # ... [Code from above]

def show_advanced_components():
    st.header(&quot;Advanced Components&quot;)
    # ... [Code from above]

if __name__ == &quot;__main__&quot;:
    main()

</code></pre>
<hr>
<p>See the full code listing at this <a href="https://www.notion.so/Streamlit-Part-2-136d6bbdbbea802f9231e0a917fe0569?pvs=21">link to the original article</a>.</p>
<h3>Conclusion</h3>
<p>By exploring these components, you're well on your way to building robust and interactive Streamlit applications. Remember, like any good workout routine, practice makes perfect. Don't be afraid to experiment and have fun with the components—your app users will thank you for it!</p>
<p>Streamlit stands out as a remarkably simple and user-friendly tool for creating web applications. Its straightforward approach allows developers to quickly transform data scripts into shareable web apps with minimal effort.</p>
<p>One of Streamlit's greatest strengths is its ability to facilitate rapid prototyping. Developers can swiftly create working prototypes that serve as tangible demonstrations of concepts or ideas. These prototypes can then be iterated upon or used as a foundation for more complex applications.</p>
<p>For small-scale applications or projects with limited scope, Streamlit excels in providing a &quot;quick and dirty&quot; solution. Its simplicity doesn't compromise functionality, making it an ideal choice for creating functional—albeit perhaps not polished—applications in a short amount of time.</p>
<p>As a prototyping tool, Streamlit is unparalleled. It allows developers to get a user interface up and running in record time, which is invaluable for testing ideas, gathering feedback, or presenting concepts to stakeholders. This rapid development cycle can significantly accelerate the overall project timeline.</p>
<p>In essence, Streamlit bridges the gap between data analysis and web development, offering a playground where ideas can quickly take shape as interactive applications. Whether you're a data scientist looking to share your findings or a developer aiming to validate a concept, Streamlit provides the tools to bring your ideas to life with remarkable ease and speed.</p>
<p><em>And just like Rick and Chris, don't forget to hydrate and maybe throw in a joke or two along the way. After all, coding is a marathon, not a sprint!</em></p>
<h3>Full Code Listing</h3>
<pre><code class="language-java"># streamlit_components_tutorial.py
import streamlit as st
import pandas as pd
import numpy as np
import plotly.express as px

def main():
    st.title(&quot;Streamlit UI Components Tutorial&quot;)

    # Sidebar Navigation
    section = st.sidebar.radio(
        &quot;Choose a section&quot;,
        [&quot;Basic Components&quot;, &quot;Layout&quot;, &quot;Input Widgets&quot;, &quot;Charts &amp; Media&quot;, &quot;Advanced Components&quot;]
    )

    if section == &quot;Basic Components&quot;:
        show_basic_components()
    elif section == &quot;Layout&quot;:
        show_layout_options()
    elif section == &quot;Input Widgets&quot;:
        show_input_widgets()
    elif section == &quot;Charts &amp; Media&quot;:
        show_charts_and_media()
    else:
        show_advanced_components()

def show_basic_components():
    st.header(&quot;Basic Text Components&quot;)

    # Title and Headers
    st.subheader(&quot;1. Text Elements&quot;)
    st.write(&quot;Basic text using st.write()&quot;)
    st.text(&quot;Fixed width text using st.text()&quot;)
    st.markdown(&quot;**Markdown** formatting is *supported*&quot;)
    st.latex(r&quot;E = mc^2&quot;)
    st.code(&quot;print('Hello, World!')&quot;, language='python')

    # Status Elements
    st.subheader(&quot;2. Status Elements&quot;)
    st.success(&quot;Success message&quot;)
    st.info(&quot;Info message&quot;)
    st.warning(&quot;Warning message&quot;)
    st.error(&quot;Error message&quot;)

    # Progress and Spinners
    st.subheader(&quot;3. Progress Indicators&quot;)
    progress_bar = st.progress(0)
    for i in range(100):
        progress_bar.progress(i + 1)

    with st.spinner(&quot;Loading...&quot;):
        pass  # Simulating work

def show_layout_options():
    st.header(&quot;Layout Options&quot;)

    # Columns
    st.subheader(&quot;1. Columns&quot;)
    col1, col2, col3 = st.columns(3)
    with col1:
        st.write(&quot;Column 1&quot;)
        st.button(&quot;Button 1&quot;)
    with col2:
        st.write(&quot;Column 2&quot;)
        st.button(&quot;Button 2&quot;)
    with col3:
        st.write(&quot;Column 3&quot;)
        st.button(&quot;Button 3&quot;)

    # Containers
    st.subheader(&quot;2. Containers&quot;)
    with st.container():
        st.write(&quot;This is inside a container&quot;)
        st.button(&quot;Container Button&quot;)

    # Expanders
    st.subheader(&quot;3. Expanders&quot;)
    with st.expander(&quot;Click to expand&quot;):
        st.write(&quot;Hidden content revealed!&quot;)
        st.image(&quot;&lt;https://placehold.co/600x400&gt;&quot;)

    # Tabs
    st.subheader(&quot;4. Tabs&quot;)
    tab1, tab2 = st.tabs([&quot;Tab 1&quot;, &quot;Tab 2&quot;])
    with tab1:
        st.write(&quot;Content for tab 1&quot;)
    with tab2:
        st.write(&quot;Content for tab 2&quot;)

def show_input_widgets():
    st.header(&quot;Input Widgets&quot;)

    # Text Inputs
    st.subheader(&quot;1. Text Inputs&quot;)
    text_input = st.text_input(&quot;Enter some text&quot;)
    text_area = st.text_area(&quot;Multiline text&quot;)

    # Numeric Inputs
    st.subheader(&quot;2. Numeric Inputs&quot;)
    number = st.number_input(&quot;Enter a number&quot;, min_value=0, max_value=100)
    slider = st.slider(&quot;Select a range&quot;, 0, 100, (25, 75))

    # Selection Widgets
    st.subheader(&quot;3. Selection Widgets&quot;)
    option = st.selectbox(
        &quot;Choose an option&quot;,
        [&quot;Option 1&quot;, &quot;Option 2&quot;, &quot;Option 3&quot;]
    )

    options = st.multiselect(
        &quot;Select multiple options&quot;,
        [&quot;Choice 1&quot;, &quot;Choice 2&quot;, &quot;Choice 3&quot;, &quot;Choice 4&quot;]
    )

    # Date and Time
    st.subheader(&quot;4. Date and Time&quot;)
    date = st.date_input(&quot;Select a date&quot;)
    time_input = st.time_input(&quot;Set a time&quot;)

    # File Uploader
    st.subheader(&quot;5. File Uploader&quot;)
    uploaded_file = st.file_uploader(&quot;Choose a file&quot;)

    # Forms
    st.subheader(&quot;6. Forms&quot;)
    with st.form(&quot;my_form&quot;):
        name = st.text_input(&quot;Name&quot;)
        age = st.number_input(&quot;Age&quot;, min_value=0)
        submit = st.form_submit_button(&quot;Submit&quot;)
        if submit:
            st.write(f&quot;Submitted: {name}, {age}&quot;)

def show_charts_and_media():
    st.header(&quot;Charts and Media&quot;)

    # Sample data for charts - using absolute values for size
    chart_data = pd.DataFrame(
        np.random.randn(20, 3),
        columns=['A', 'B', 'C']
    )

    # Line Chart
    st.subheader(&quot;1. Line Chart&quot;)
    st.line_chart(chart_data)

    # Area Chart
    st.subheader(&quot;2. Area Chart&quot;)
    st.area_chart(chart_data)

    # Bar Chart
    st.subheader(&quot;3. Bar Chart&quot;)
    st.bar_chart(chart_data)

    # Plotly Scatter Chart - using absolute values for size
    st.subheader(&quot;4. Plotly Scatter Chart&quot;)
    # Create size values that are always positive
    chart_data['size'] = np.abs(chart_data['C']) * 20 + 10  # Scale and offset to ensure visible size
    fig = px.scatter(
        chart_data,
        x='A',
        y='B',
        size='size',
        title='Scatter Plot with Varying Point Sizes'
    )
    st.plotly_chart(fig)

    # Display Images
    st.subheader(&quot;5. Images&quot;)
    st.image(&quot;&lt;https://placehold.co/600x400&gt;&quot;, caption=&quot;Sample Image&quot;)

    # Display Video
    st.subheader(&quot;6. Video&quot;)
    st.video(&quot;&lt;https://placehold.co/600x400&gt;&quot;)

def show_advanced_components():
    st.header(&quot;Advanced Components&quot;)

    # Cache demonstration
    @st.cache_data
    def expensive_computation(a, b):
        return a + b

    # Session State
    st.subheader(&quot;1. Session State&quot;)
    if 'count' not in st.session_state:
        st.session_state.count = 0

    if st.button(&quot;Increment&quot;):
        st.session_state.count += 1

    st.write(&quot;Count:&quot;, st.session_state.count)

    # Cached Function
    st.subheader(&quot;2. Cached Computation&quot;)
    result = expensive_computation(10, 20)
    st.write(&quot;Cached Result:&quot;, result)

    # Custom HTML/CSS
    st.subheader(&quot;3. Custom HTML/CSS&quot;)
    st.markdown(&quot;&quot;&quot;
        &lt;style&gt;
        .custom-text {
            color: red;
            font-size: 20px;
        }
        &lt;/style&gt;
        &lt;p class='custom-text'&gt;Styled text using HTML and CSS!&lt;/p&gt;
    &quot;&quot;&quot;, unsafe_allow_html=True)

    # Balloons
    st.subheader(&quot;4. Fun Elements&quot;)
    if st.button(&quot;Celebrate&quot;):
        st.balloons()

if __name__ == &quot;__main__&quot;:
    main()
</code></pre>

UI Component | Purpose | Description | Example Usage
-- | -- | -- | --
st.text() | Display text | Writes fixed-width and preformatted text | st.text("Hello, Streamlit!")
st.markdown() | Format text | Displays string formatted as Markdown | st.markdown("**Bold** and *italic* text")
st.button() | Create clickable button | Displays a button widget | if st.button("Click me"): st.write("Button clicked!")
st.sidebar | Create side navigation | Adds widgets to a sidebar | st.sidebar.selectbox("Choose an option", ["A", "B", "C"])
st.columns() | Create multi-column layout | Inserts multiple columns for parallel content | col1, col2 = st.columns(2)
st.form() | Group input widgets | Creates a form for batch input submission | with st.form("my_form"): st.form_submit_button("Submit")
st.plotly_chart() | Display interactive charts | Renders Plotly chart in the app | st.plotly_chart(fig)
st.cache_data | Optimize performance | Caches function output to improve app speed | @st.cache_data def expensive_computation(): ...
st.header() | Add header | Displays text in header format | st.header("Main Section")
st.subheader() | Add subheader | Displays text in subheader format | st.subheader("Subsection")
st.slider() | Create input slider | Displays a slider widget for numerical input | age = st.slider("Select age", 0, 100, 25)
st.selectbox() | Create dropdown | Displays a dropdown menu for selection | option = st.selectbox("Choose one", ["A", "B", "C"])
st.multiselect() | Create multi-select | Displays a multi-select widget | options = st.multiselect("Select multiple", ["X", "Y", "Z"])
st.checkbox() | Create checkbox | Displays a checkbox for boolean input | agree = st.checkbox("I agree to the terms")
st.radio() | Create radio buttons | Displays radio buttons for single selection | gender = st.radio("Gender", ["Male", "Female", "Other"])
st.text_input() | Create text input | Displays a single-line text input widget | name = st.text_input("Enter your name")
st.text_area() | Create text area | Displays a multi-line text input widget | description = st.text_area("Describe yourself")
st.date_input() | Create date picker | Displays a date input widget | date = st.date_input("Select a date")
st.time_input() | Create time picker | Displays a time input widget | time = st.time_input("Select a time")
st.file_uploader() | Create file uploader | Displays a file upload widget | file = st.file_uploader("Choose a file")
st.color_picker() | Create color picker | Displays a color picker widget | color = st.color_picker("Choose a color")
st.expander() | Create expandable section | Creates a collapsible container | with st.expander("See explanation"): st.write("Details here")
st.tabs() | Create tabbed interface | Organizes content into tabs | tab1, tab2 = st.tabs(["Tab 1", "Tab 2"])


<hr>
<h2>Related links</h2>
<ul>
<li><a href="https://github.com/RichardHightower/streamlit_tutorial">Github repo for streamlit tutorial</a></li>
<li><a href="https://docs.streamlit.io/">Official Streamlit documentation</a></li>
<li><a href="https://streamlit.io/gallery">Streamlit Gallery</a> - for inspiration and examples</li>
<li><a href="https://www.notion.so/Article-Streamlit-Part-3-Form-Validation-Part-1-13cd6bbdbbea8020ad11fb13b103119d?pvs=21">Article: Streamlit Part 3 - Form Validation Part 1</a></li>
<li><a href="https://www.notion.so/Streamlit-Part-2-Layouts-Components-and-Graphs-137d6bbdbbea80d087c4ead0e0bee592?pvs=21">Streamlit Part 2: Layouts, Components and Graphs</a></li>
<li><a href="https://www.notion.so/Part-1-Conversation-about-Streamlit-while-walking-in-the-park-133d6bbdbbea81cf8195c8ccdb1ec17c?pvs=21"><strong>Part 1: Conversation about Streamlit while walking in the park</strong></a></li>
<li><a href="https://www.notion.so/Article-Streamlit-Part-4-Form-Validation-Part-2-140d6bbdbbea8006b975c2848f28e452?pvs=21">Article: Streamlit Part 4 - Form Validation Part 2</a></li>
</ul>
<hr>
<h2>About the Author</h2>
<p>Rick Hightower is a seasoned software engineer and technology enthusiast with a passion for exploring cutting-edge tools in data science and web development. With years of experience in the tech industry, Rick enjoys simplifying complex processes and making technology accessible to developers of all skill levels.</p>
<p>An advocate for continuous learning, Rick shares his knowledge through articles and tutorials, helping others navigate the ever-evolving landscape of software development. His exploration of Streamlit's UI components demonstrates his commitment to empowering developers to create engaging and interactive applications.</p>
<p>When not coding or writing, Rick can be found at the gym, blending his love for fitness with technology, or engaging in thought-provoking conversations about the future of tech with fellow enthusiasts.</p>
<hr>
<p><strong>Happy coding with Streamlit! If you have any questions or need more help, feel free to explore the <a href="https://docs.streamlit.io/">official Streamlit documentation</a> or reach out to the community.</strong></p>
<p>🚀 Exciting update on the Rick and Chris coding journey! 💻💪</p>
<p>Hey LinkedIn fam! Remember our dynamic duo, Rick and Chris? They're back at it, pumping iron and pumping out code! This time, they're diving deep into Streamlit to create some seriously cool UIs for their data engineering flows, AI projects, and ML models.</p>
<p>🏋️‍♂️ Between sets at the gym, these tech enthusiasts are flexing their coding muscles with Streamlit's powerful components. They're turning complex data into eye-catching visualizations faster than you can say &quot;one more rep!&quot;</p>
<p>🧠 Their latest article breaks down Streamlit's layout options, interactive elements, and graphing capabilities. It's a must-read for anyone looking to level up their data presentation game.</p>
<p>💡 Key takeaways:</p>
<ul>
<li>Streamlit simplifies the creation of responsive, interactive web apps for data projects</li>
<li>You can craft impressive UIs with minimal Python code</li>
<li>It's ideal for rapid prototyping and showcasing AI and ML models</li>
</ul>
<p>🔗 Check out the full article to see how Rick and Chris are making data science look good (almost as good as their gym gains 😉).</p>
<p>Have you used Streamlit in your projects? Share your experiences below! And remember, whether you're lifting weights or coding, consistency is key! 💪💻 #DataScience #Streamlit #CodingAndFitness #TechInnovationon</p>
<!-- notionvc: d2077dc2-1538-4426-b851-37e06a93d928 --># Streamlit Part 2: Layouts, Components and Graphs

**Gym Geeks: When Iron Pumping Meets Data Crunching**

*On a crisp morning at the local gym, Rick and Chris were lifting weights and discussing the next steps in Rick's Streamlit journey. Amidst the clanking of dumbbells and the hum of treadmills, their conversation delved deeper into the world of Streamlit's UI components. [[Rick and Chris, our favorite tech-obsessed gym rats, were at it again](https://www.notion.so/Part-1-Conversation-about-Streamlit-while-walking-in-the-park-133d6bbdbbea81cf8195c8ccdb1ec17c?pvs=21)](https://www.notion.so/Part-1-Conversation-about-Streamlit-while-walking-in-the-park-133d6bbdbbea81cf8195c8ccdb1ec17c?pvs=21), discussing Streamlit components between sets of bench presses.*

**Rick:** (grunting as he pushes up the barbell) "Hey Chris, remember that Streamlit app [[we talked about last time](https://www.notion.so/Part-1-Conversation-about-Streamlit-while-walking-in-the-park-133d6bbdbbea81cf8195c8ccdb1ec17c?pvs=21)](https://www.notion.so/Part-1-Conversation-about-Streamlit-while-walking-in-the-park-133d6bbdbbea81cf8195c8ccdb1ec17c?pvs=21)? I've been thinking..." (Chris gets on the bench and Rick spots him)

![bench_press.webp](https://prod-files-secure.s3.us-west-2.amazonaws.com/65913469-18c4-46a6-9302-ae4e3f1c94aa/87d0f436-49f6-4fb6-8241-17b6fbc84694/bench_press.webp)

**Chris:** (spotting Rick) "Careful with that weight, bro. What's on your mind?"

**Rick:** "Hey Chris, I've been digging into Streamlit since our last chat. The basics are great, but I want to make my app more interactive and engaging. Any tips on how to step it up?"

**Chris:** "Absolutely! Streamlit has a wealth of UI components that can really bring your app to life. It's like having a Swiss Army knife for app development. I remember like it was our walk in the park and UIs are no walk in the park these days if you know what I mean. You know what I mean"

**Rick:** "Yeah Chris.. I know what you mean. That sounds handy. But with so many options, I'm not sure where to start. How do I choose the right components?"

**Chris:** "Think of building your app like planning a road trip. You need a map to guide you. Start with the basic components as your foundation, then add input widgets, layouts, and visualizations as needed."

**Rick:** "Good analogy. So, the basic components are my starting point?"

**Chris:** "Exactly. They're like the essential items in your travel bag—text elements, headers, and status messages. From there, you can organize your content using layout options."

**Rick:** "I see. And layout options help structure the app?"

**Chris:** "Yes, they're like the itinerary for your trip, ensuring everything is in order. You can use columns, tabs, and expanders to make your app user-friendly."

**Rick:** "Got it. What about making the app interactive?"

**Chris:** "That's where input widgets come in. They allow users to interact with your app, kind of like stops along your journey where you can explore and engage."

**Rick:** "Nice! And how do I display data in a more visual way?"

**Chris:** "You can use charts and media components. They're like the photos you take during your trip, capturing important moments and data in a visual format."

**Rick:** "This is making sense. Any advanced features I should be aware of? I need to track state of some complex interaction and sometimes it seems like what I want to display is just not available in the right component."

**Chris:** "Definitely. Streamlit offers session state management and caching to optimize performance. Plus, you can customize the look and feel with HTML and CSS, adding your personal touch. What do you want to build as your first app?"

**Rick:** (setting the bar back on the rack and sitting up) "Well, we've got all these data engineering workflows and ML models, right? But showing them off to the team is always such a pain."

**Chris:** (nodding) "Tell me about it. Last week, I spent more time making slides than actually coding."

**Rick:** (reaching for his water bottle) "Exactly! So I was thinking, what if we could use Streamlit to whip up quick UIs for our projects? You know, something to visualize our data pipelines, showcase our AI experiments..."

**Chris:** (eyes lighting up) "Dude, that's brilliant! We could have interactive dashboards up and running in no time. Imagine demoing our latest sentiment analysis model with just a few lines of code!"

**Rick:** (grinning) "Right? And we could add some fancy charts to show off our data preprocessing steps. The project managers would love it."

**Chris:** (laughing) "Look at us, talking about data visualization while surrounded by gym bros comparing bicep sizes. We're such nerds. Also, look at this gun show! (Chris does a double bicep pose and kisses his left bicep)"

**Rick:** (flexing playfully) "Hey, we're building our mental muscles here. Besides where is the rest of your bicep?"

**Chris:** (rolling his eyes) "Alright, Mr. Big Data. You look like Johnny Bravo! Have you heard of leg day? Let's hit the leg press and you can tell me more about these Streamlit components you've been researching. Then we can hit the coffee shop and dive in and make some nice dashboards and visualization of our hard work!"

**Rick:** "Absolutely. Let's dive in!"

*As they moved to the next machine, their conversation drifted from rep counts to component counts, from sets to datasets. Little did they know, their gym session was about to turn into an impromptu coding workshop, proving once again that for Rick and Chris, the line between pumping iron and pushing pixels was delightfully blurred.*

*After their invigorating gym session, Rick and Chris headed to the local coffee shop. With laptops out and coffee in hand, they dove deep into the world of Streamlit, their excitement palpable in the cozy atmosphere.*

**Chris:** "Alright, Rick, let's explore some of Streamlit's coolest features. We'll cover everything from basic components to advanced tricks."

**Rick:** "Sounds great! Where do we start?"

**Chris:** "Let's begin with the basics and work our way up. We'll cover text elements, layout options, input widgets, charts, and even some advanced components."

**Rick:** "Perfect. I'm ready to learn!"

*As they typed away, Chris guided Rick through various Streamlit components, explaining each one's purpose and demonstrating its implementation. Their coding session covered:*

1. Basic Components: Text elements and status indicators
2. Layout Options: Columns, containers, expanders, and tabs
3. Input Widgets: Text inputs, numeric inputs, and selection widgets
4. Charts and Media: Visualizations and embedding images/videos
5. Advanced Components: Session state, caching, and custom styling

*With each new concept, Rick's eyes lit up, seeing the potential for his own projects. As their coffee cups emptied, their Streamlit knowledge filled up, setting the stage for the detailed exploration that follows in this article.*

*With renewed enthusiasm, Rick felt ready to tackle Streamlit's components, confident that his app would soon flex its new muscles. (Be sure to check out [[part 1 of this article series](https://www.notion.so/Rick-Hightower-Tech-Leader-fc7bba8f8a0444d99c2c6cd395c27225?pvs=21)](https://www.notion.so/Rick-Hightower-Tech-Leader-fc7bba8f8a0444d99c2c6cd395c27225?pvs=21).)*

---

## Exploring Streamlit UI Components

In this installment, we'll delve into the various UI components that Streamlit offers, enhancing your ability to build interactive and engaging web applications. We'll walk through a comprehensive example that demonstrates these components in action.

### Setting Up Your Environment

Before we start, ensure you have the necessary packages installed.

```bash
# Install conda or another python package manage of your choice
brew install conda 

# Create a new conda environment named 'streamlit' with Python 3.12
conda create -n streamlit python=3.12

# Activate the environment
conda activate streamlit

# Install all required packages
pip install streamlit pandas numpy plotly

```

This code snippet provides instructions for setting up a Python environment for Streamlit development: 

1. Install Conda: Chris recommends [Conda](https://anaconda.org/anaconda/conda) as the package manager, which can be installed via Homebrew on macOS. You can also use other package managers to install [Conda](https://anaconda.org/anaconda/conda) or download it directly from their website. We opted for [[Miniconda](https://docs.anaconda.com/miniconda/)](https://docs.anaconda.com/miniconda/), a lightweight distribution of Conda that includes only Python and essential packages, allowing users to create isolated environments and install additional packages as needed.
2. Create a new Conda environment: This step creates a dedicated environment named 'streamlit' using Python 3.12. This approach allows us to use different versions of Python on the same development machine.
3. Activate the environment: This command switches to the newly created 'streamlit' environment, allowing us to install packages without affecting our other environments.
4. Install required packages: Lastly, it uses pip to install Streamlit along with other necessary libraries (pandas, numpy, and plotly). Pip is the package manager used for installing Python modules.

These steps ensure a clean, isolated environment for Streamlit development with all the necessary dependencies.

### Running the Application

Create a new directory for your project and navigate into it:

```bash
mkdir streamlit-tutorial
cd streamlit-tutorial

```

The full code listing can be found at this [[link](https://www.notion.so/Streamlit-Part-2-136d6bbdbbea802f9231e0a917fe0569?pvs=21)](https://www.notion.so/Streamlit-Part-2-136d6bbdbbea802f9231e0a917fe0569?pvs=21). 

Save the code provided below into a file named `streamlit_components_tutorial.py`. Then, run the application with:

```bash
streamlit run streamlit_components_tutorial.py

```

---

The command `streamlit run streamlit_components_tutorial.py` does the following:

- Executes the Streamlit application defined in the file `streamlit_components_tutorial.py`
- Starts a local web server to host the Streamlit application
- Automatically opens a web browser window to display the application
- Enables hot-reloading, which means any changes made to the script will automatically update the application in real-time

This command is essential for running and testing Streamlit applications during development, allowing you to see your app in action and make iterative improvements.

Streamlit is an open-source Python library designed for creating web applications for data science and machine learning projects. It allows developers to quickly build interactive, data-driven applications with minimal code. Here are some key features of Streamlit:

- Easy to use: Streamlit's simple API allows developers to create web apps with just a few lines of Python code.
- Data-centric: It's specifically designed for data science and machine learning workflows, making it easy to display data, charts, and model results.
- Interactive: Streamlit provides various widgets and components for user interaction, allowing for dynamic, responsive applications.
- Fast prototyping: It enables rapid development and iteration of data apps, perfect for quick demonstrations or proof-of-concept projects.
- Customizable: While simple to start with, Streamlit also offers options for more advanced customization and styling.
- Integration: It integrates well with popular data science libraries like Pandas, NumPy, Matplotlib, and Plotly.

Streamlit turns data scripts into shareable web apps in minutes, not weeks. It's ideal for data scientists who want to create and share beautiful, custom web apps for machine learning and data science.

### Step-by-Step Guide to Streamlit Components

### 1. Basic Components

These are the foundational elements for displaying text and messages.

- **Text Elements**: Use `st.write()`, `st.text()`, and `st.markdown()` to display text in various formats.
- **Status Elements**: Display messages like success, info, warning, and error using `st.success()`, `st.info()`, etc.
- **Progress Indicators**: Show progress bars and spinners to indicate ongoing processes.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65913469-18c4-46a6-9302-ae4e3f1c94aa/124e960b-84fb-48d7-8c6a-a2e677e94cb1/image.png)

*Example:*

```python
st.header("Basic Text Components")

st.subheader("1. Text Elements")
st.write("Basic text using st.write()")
st.text("Fixed width text using st.text()")
st.markdown("**Markdown** formatting is *supported*")
st.latex(r"E = mc^2")
st.code("print('Hello, World!')", language='python')

st.subheader("2. Status Elements")
st.success("Success message")
st.info("Info message")
st.warning("Warning message")
st.error("Error message")

st.subheader("3. Progress Indicators")
progress_bar = st.progress(0)
for i in range(100):
    progress_bar.progress(i + 1)

with st.spinner("Loading..."):
    pass  # Simulating work

```

This code snippet showcases the use of basic Streamlit components for displaying text and status indicators:

- **Text Elements:** It demonstrates how to use `st.write()`, `st.text()`, and `st.markdown()` to display text in various formats, including basic text, fixed-width text, and formatted markdown.
- **Status Elements:** The code exemplifies the use of status messages such as `st.success()`, `st.info()`, `st.warning()`, and `st.error()` to present different types of notifications.
- **Progress Indicators:** It illustrates how to create a progress bar using `st.progress()` and simulate a loading process with `st.spinner()`.

### 2. Layout Options

Organize your app's content with layout components.

- **Columns**: Arrange content side by side.
- **Containers**: Group related elements together.
- **Expanders**: Hide and reveal content.
- **Tabs**: Separate content into different tabs.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65913469-18c4-46a6-9302-ae4e3f1c94aa/ea057755-4f0e-411c-9c8d-9fabc5fad4f9/image.png)

*Example:*

```python
st.header("Layout Options")

st.subheader("1. Columns")
col1, col2, col3 = st.columns(3)
with col1:
    st.write("Column 1")
    st.button("Button 1")
with col2:
    st.write("Column 2")
    st.button("Button 2")
with col3:
    st.write("Column 3")
    st.button("Button 3")

st.subheader("2. Containers")
with st.container():
    st.write("This is inside a container")
    st.button("Container Button")

st.subheader("3. Expanders")
with st.expander("Click to expand"):
    st.write("Hidden content revealed!")
    st.image("<https://placehold.co/600x400>")

st.subheader("4. Tabs")
tab1, tab2 = st.tabs(["Tab 1", "Tab 2"])
with tab1:
    st.write("Content for tab 1")
with tab2:
    st.write("Content for tab 2")

```

This code snippet demonstrates various layout options in Streamlit:

- **Columns:** It creates three columns using `st.columns(3)`. Each column contains a text label and a button, showcasing how to arrange elements side by side.
- **Containers:** The code uses `st.container()` to group related elements together. In this case, it contains a text and a button.
- **Expanders:** An expandable section is created with `st.expander()`. When clicked, it reveals hidden content, including text and an image.
- **Tabs:** The code demonstrates the use of `st.tabs()` to create two tabs. Each tab contains different content, allowing for organized presentation of information.

These layout options help in creating a structured and user-friendly interface for Streamlit applications, enhancing the overall user experience and content organization.

### 3. Input Widgets

Collect user input through interactive widgets.

- **Text Inputs**: Single-line and multi-line text fields.
- **Numeric Inputs**: Number inputs and sliders.
- **Selection Widgets**: Dropdowns and multi-select boxes.
- **Date and Time Inputs**: Pickers for dates and times.
- **File Uploader**: Allow users to upload files.
- **Forms**: Group inputs into a form with a submit button.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65913469-18c4-46a6-9302-ae4e3f1c94aa/a9171942-a535-4960-ad6a-e81cf029eb45/image.png)

*Example:*

```python
st.header("Input Widgets")

st.subheader("1. Text Inputs")
text_input = st.text_input("Enter some text")
text_area = st.text_area("Multiline text")

st.subheader("2. Numeric Inputs")
number = st.number_input("Enter a number", min_value=0, max_value=100)
slider = st.slider("Select a range", 0, 100, (25, 75))

st.subheader("3. Selection Widgets")
option = st.selectbox("Choose an option", ["Option 1", "Option 2", "Option 3"])
options = st.multiselect("Select multiple options", ["Choice 1", "Choice 2", "Choice 3", "Choice 4"])

st.subheader("4. Date and Time")
date = st.date_input("Select a date")
time_input = st.time_input("Set a time")

st.subheader("5. File Uploader")
uploaded_file = st.file_uploader("Choose a file")

st.subheader("6. Forms")
with st.form("my_form"):
    name = st.text_input("Name")
    age = st.number_input("Age", min_value=0)
    submit = st.form_submit_button("Submit")
    if submit:
        st.write(f"Submitted: {name}, {age}")

```

*Remember, collecting user input is crucial for interactive applications, just like proper form is crucial for effective workouts!*

This code listing demonstrates various Streamlit components for creating interactive web applications. It covers:

- Basic components like text elements and status indicators
- Layout options including columns, containers, expanders, and tabs
- Input widgets such as text inputs, numeric inputs, selection widgets, date/time pickers, file uploaders, and forms
- Charts and media components for data visualization and displaying images/videos
- Advanced components like session state, caching, custom HTML/CSS, and fun elements

The code is structured into separate functions for each section, making it easy to understand and maintain. It also includes a main function with a sidebar for navigation between different sections of the tutorial.

### 4. Charts and Media

Visualize data and display media content.

- **Charts**: Line, area, bar charts, and integration with Plotly.
- **Images**: Display images from URLs or local files.
- **Videos**: Embed videos into your app.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65913469-18c4-46a6-9302-ae4e3f1c94aa/268ce427-95e1-44ca-8010-1663302ef95f/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65913469-18c4-46a6-9302-ae4e3f1c94aa/4e63fa96-b2da-4c02-84aa-6e4008aec697/image.png)

*Example:*

```python
st.header("Charts and Media")

chart_data = pd.DataFrame(np.random.randn(20, 3), columns=['A', 'B', 'C'])

st.subheader("1. Line Chart")
st.line_chart(chart_data)

st.subheader("2. Area Chart")
st.area_chart(chart_data)

st.subheader("3. Bar Chart")
st.bar_chart(chart_data)

st.subheader("4. Plotly Scatter Chart")
chart_data['size'] = np.abs(chart_data['C']) * 20 + 10
fig = px.scatter(
    chart_data,
    x='A',
    y='B',
    size='size',
    title='Scatter Plot with Varying Point Sizes'
)
st.plotly_chart(fig)

st.subheader("5. Images")
st.image("<https://placehold.co/600x400>", caption="Sample Image")

st.subheader("6. Video")
st.video("<https://www.youtube.com/watch?v=dQw4w9WgXcQ>")

```

*Pro Tip: Just like how a good playlist can energize your workout, adding media elements can enhance user engagement in your app.*

This code listing demonstrates various Streamlit components for creating interactive web applications. It covers:

- Basic components like text elements and status indicators
- Layout options including columns, containers, expanders, and tabs
- Input widgets such as text inputs, numeric inputs, selection widgets, date/time pickers, file uploaders, and forms
- Charts and media components for data visualization and displaying images/videos
- Advanced components like session state, caching, custom HTML/CSS, and fun elements

The code is structured into separate functions for each section, making it easy to understand and maintain. It also includes a main function with a sidebar for navigation between different sections of the tutorial.

### 5. Advanced Components

Take your app to the next level with advanced features.

- **Session State**: Maintain state between runs.
- **Caching**: Improve performance by caching expensive computations.
- **Custom HTML/CSS**: Add custom styling to your app.
- **Fun Elements**: Add balloons and other playful components.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65913469-18c4-46a6-9302-ae4e3f1c94aa/aad0d235-5884-46b6-b10f-a88cad72d762/image.png)

*Example:*

```python
st.header("Advanced Components")

@st.cache_data
def expensive_computation(a, b):
    return a + b

st.subheader("1. Session State")
if 'count' not in st.session_state:
    st.session_state.count = 0

if st.button("Increment"):
    st.session_state.count += 1

st.write("Count:", st.session_state.count)

st.subheader("2. Cached Computation")
result = expensive_computation(10, 20)
st.write("Cached Result:", result)

st.subheader("3. Custom HTML/CSS")
st.markdown("""
    <style>
    .custom-text {
        color: red;
        font-size: 20px;
    }
    </style>
    <p class='custom-text'>Styled text using HTML and CSS!</p>
""", unsafe_allow_html=True)

st.subheader("4. Fun Elements")
if st.button("Celebrate"):
    st.balloons()

```

*Adding a 'Celebrate' button is like giving yourself a high-five after a great workout session!*

The code listing provided is a comprehensive Streamlit application that demonstrates various UI components and features. Here's a breakdown of its structure and contents:

- It starts with necessary imports, including Streamlit, Pandas, NumPy, datetime, and Plotly Express.
- The `main()` function serves as the entry point, setting up the app's title and sidebar navigation.
- The app is divided into five main sections: Basic Components, Layout, Input Widgets, Charts & Media, and Advanced Components.
- Each section is implemented as a separate function (e.g., `show_basic_components()`, `show_layout_options()`, etc.).
- The code demonstrates a wide range of Streamlit features, including:
    - Text elements and status indicators
    - Layout options like columns, containers, expanders, and tabs
    - Various input widgets such as text inputs, numeric inputs, and selection widgets
    - Data visualization using charts and media display capabilities
    - Advanced features like session state, caching, and custom HTML/CSS
- The structure allows for easy navigation between different sections using the sidebar.
- The code is well-organized and modular, making it easy to understand and extend.

This comprehensive example serves as an excellent tutorial for developers looking to explore Streamlit's capabilities and build interactive web applications efficiently.

### Full Code Listing

Here's the complete code for the tutorial app:

```python
# streamlit_components_tutorial.py
import streamlit as st
import pandas as pd
import numpy as np
from datetime import datetime, time
import plotly.express as px

def main():
    st.title("Streamlit UI Components Tutorial")

    # Sidebar Navigation
    section = st.sidebar.radio(
        "Choose a section",
        ["Basic Components", "Layout", "Input Widgets", "Charts & Media", "Advanced Components"]
    )

    if section == "Basic Components":
        show_basic_components()
    elif section == "Layout":
        show_layout_options()
    elif section == "Input Widgets":
        show_input_widgets()
    elif section == "Charts & Media":
        show_charts_and_media()
    else:
        show_advanced_components()

def show_basic_components():
    st.header("Basic Text Components")
    # ... [Code from above]

def show_layout_options():
    st.header("Layout Options")
    # ... [Code from above]

def show_input_widgets():
    st.header("Input Widgets")
    # ... [Code from above]

def show_charts_and_media():
    st.header("Charts and Media")
    # ... [Code from above]

def show_advanced_components():
    st.header("Advanced Components")
    # ... [Code from above]

if __name__ == "__main__":
    main()

```

---

See the full code listing at this [[link to the original article](https://www.notion.so/Streamlit-Part-2-136d6bbdbbea802f9231e0a917fe0569?pvs=21)](https://www.notion.so/Streamlit-Part-2-136d6bbdbbea802f9231e0a917fe0569?pvs=21). 

### Conclusion

By exploring these components, you're well on your way to building robust and interactive Streamlit applications. Remember, like any good workout routine, practice makes perfect. Don't be afraid to experiment and have fun with the components—your app users will thank you for it!

Streamlit stands out as a remarkably simple and user-friendly tool for creating web applications. Its straightforward approach allows developers to quickly transform data scripts into shareable web apps with minimal effort.

One of Streamlit's greatest strengths is its ability to facilitate rapid prototyping. Developers can swiftly create working prototypes that serve as tangible demonstrations of concepts or ideas. These prototypes can then be iterated upon or used as a foundation for more complex applications.

For small-scale applications or projects with limited scope, Streamlit excels in providing a "quick and dirty" solution. Its simplicity doesn't compromise functionality, making it an ideal choice for creating functional—albeit perhaps not polished—applications in a short amount of time.

As a prototyping tool, Streamlit is unparalleled. It allows developers to get a user interface up and running in record time, which is invaluable for testing ideas, gathering feedback, or presenting concepts to stakeholders. This rapid development cycle can significantly accelerate the overall project timeline.

In essence, Streamlit bridges the gap between data analysis and web development, offering a playground where ideas can quickly take shape as interactive applications. Whether you're a data scientist looking to share your findings or a developer aiming to validate a concept, Streamlit provides the tools to bring your ideas to life with remarkable ease and speed.

*And just like Rick and Chris, don't forget to hydrate and maybe throw in a joke or two along the way. After all, coding is a marathon, not a sprint!*

### Full Code Listing

```java
# streamlit_components_tutorial.py
import streamlit as st
import pandas as pd
import numpy as np
import plotly.express as px

def main():
    st.title("Streamlit UI Components Tutorial")

    # Sidebar Navigation
    section = st.sidebar.radio(
        "Choose a section",
        ["Basic Components", "Layout", "Input Widgets", "Charts & Media", "Advanced Components"]
    )

    if section == "Basic Components":
        show_basic_components()
    elif section == "Layout":
        show_layout_options()
    elif section == "Input Widgets":
        show_input_widgets()
    elif section == "Charts & Media":
        show_charts_and_media()
    else:
        show_advanced_components()

def show_basic_components():
    st.header("Basic Text Components")

    # Title and Headers
    st.subheader("1. Text Elements")
    st.write("Basic text using st.write()")
    st.text("Fixed width text using st.text()")
    st.markdown("**Markdown** formatting is *supported*")
    st.latex(r"E = mc^2")
    st.code("print('Hello, World!')", language='python')

    # Status Elements
    st.subheader("2. Status Elements")
    st.success("Success message")
    st.info("Info message")
    st.warning("Warning message")
    st.error("Error message")

    # Progress and Spinners
    st.subheader("3. Progress Indicators")
    progress_bar = st.progress(0)
    for i in range(100):
        progress_bar.progress(i + 1)

    with st.spinner("Loading..."):
        pass  # Simulating work

def show_layout_options():
    st.header("Layout Options")

    # Columns
    st.subheader("1. Columns")
    col1, col2, col3 = st.columns(3)
    with col1:
        st.write("Column 1")
        st.button("Button 1")
    with col2:
        st.write("Column 2")
        st.button("Button 2")
    with col3:
        st.write("Column 3")
        st.button("Button 3")

    # Containers
    st.subheader("2. Containers")
    with st.container():
        st.write("This is inside a container")
        st.button("Container Button")

    # Expanders
    st.subheader("3. Expanders")
    with st.expander("Click to expand"):
        st.write("Hidden content revealed!")
        st.image("https://placehold.co/600x400")

    # Tabs
    st.subheader("4. Tabs")
    tab1, tab2 = st.tabs(["Tab 1", "Tab 2"])
    with tab1:
        st.write("Content for tab 1")
    with tab2:
        st.write("Content for tab 2")

def show_input_widgets():
    st.header("Input Widgets")

    # Text Inputs
    st.subheader("1. Text Inputs")
    text_input = st.text_input("Enter some text")
    text_area = st.text_area("Multiline text")

    # Numeric Inputs
    st.subheader("2. Numeric Inputs")
    number = st.number_input("Enter a number", min_value=0, max_value=100)
    slider = st.slider("Select a range", 0, 100, (25, 75))

    # Selection Widgets
    st.subheader("3. Selection Widgets")
    option = st.selectbox(
        "Choose an option",
        ["Option 1", "Option 2", "Option 3"]
    )

    options = st.multiselect(
        "Select multiple options",
        ["Choice 1", "Choice 2", "Choice 3", "Choice 4"]
    )

    # Date and Time
    st.subheader("4. Date and Time")
    date = st.date_input("Select a date")
    time_input = st.time_input("Set a time")

    # File Uploader
    st.subheader("5. File Uploader")
    uploaded_file = st.file_uploader("Choose a file")

    # Forms
    st.subheader("6. Forms")
    with st.form("my_form"):
        name = st.text_input("Name")
        age = st.number_input("Age", min_value=0)
        submit = st.form_submit_button("Submit")
        if submit:
            st.write(f"Submitted: {name}, {age}")

def show_charts_and_media():
    st.header("Charts and Media")

    # Sample data for charts - using absolute values for size
    chart_data = pd.DataFrame(
        np.random.randn(20, 3),
        columns=['A', 'B', 'C']
    )

    # Line Chart
    st.subheader("1. Line Chart")
    st.line_chart(chart_data)

    # Area Chart
    st.subheader("2. Area Chart")
    st.area_chart(chart_data)

    # Bar Chart
    st.subheader("3. Bar Chart")
    st.bar_chart(chart_data)

    # Plotly Scatter Chart - using absolute values for size
    st.subheader("4. Plotly Scatter Chart")
    # Create size values that are always positive
    chart_data['size'] = np.abs(chart_data['C']) * 20 + 10  # Scale and offset to ensure visible size
    fig = px.scatter(
        chart_data,
        x='A',
        y='B',
        size='size',
        title='Scatter Plot with Varying Point Sizes'
    )
    st.plotly_chart(fig)

    # Display Images
    st.subheader("5. Images")
    st.image("https://placehold.co/600x400", caption="Sample Image")

    # Display Video
    st.subheader("6. Video")
    st.video("https://placehold.co/600x400")

def show_advanced_components():
    st.header("Advanced Components")

    # Cache demonstration
    @st.cache_data
    def expensive_computation(a, b):
        return a + b

    # Session State
    st.subheader("1. Session State")
    if 'count' not in st.session_state:
        st.session_state.count = 0

    if st.button("Increment"):
        st.session_state.count += 1

    st.write("Count:", st.session_state.count)

    # Cached Function
    st.subheader("2. Cached Computation")
    result = expensive_computation(10, 20)
    st.write("Cached Result:", result)

    # Custom HTML/CSS
    st.subheader("3. Custom HTML/CSS")
    st.markdown("""
        <style>
        .custom-text {
            color: red;
            font-size: 20px;
        }
        </style>
        <p class='custom-text'>Styled text using HTML and CSS!</p>
    """, unsafe_allow_html=True)

    # Balloons
    st.subheader("4. Fun Elements")
    if st.button("Celebrate"):
        st.balloons()

if __name__ == "__main__":
    main()
```

| **UI Component** | **Purpose** | **Description** | **Example Usage** |
| --- | --- | --- | --- |
| st.text() | Display text | Writes fixed-width and preformatted text | `st.text("Hello, Streamlit!")` |
| st.markdown() | Format text | Displays string formatted as Markdown | `st.markdown("**Bold** and *italic* text")` |
| st.button() | Create clickable button | Displays a button widget | `if st.button("Click me"): st.write("Button clicked!")` |
| st.sidebar | Create side navigation | Adds widgets to a sidebar | `st.sidebar.selectbox("Choose an option", ["A", "B", "C"])` |
| st.columns() | Create multi-column layout | Inserts multiple columns for parallel content | `col1, col2 = st.columns(2)` |
| st.form() | Group input widgets | Creates a form for batch input submission | `with st.form("my_form"): st.form_submit_button("Submit")` |
| st.plotly_chart() | Display interactive charts | Renders Plotly chart in the app | `st.plotly_chart(fig)` |
| st.cache_data | Optimize performance | Caches function output to improve app speed | `@st.cache_data def expensive_computation(): ...` |
| st.header() | Add header | Displays text in header format | `st.header("Main Section")` |
| st.subheader() | Add subheader | Displays text in subheader format | `st.subheader("Subsection")` |
| st.slider() | Create input slider | Displays a slider widget for numerical input | `age = st.slider("Select age", 0, 100, 25)` |
| st.selectbox() | Create dropdown | Displays a dropdown menu for selection | `option = st.selectbox("Choose one", ["A", "B", "C"])` |
| st.multiselect() | Create multi-select | Displays a multi-select widget | `options = st.multiselect("Select multiple", ["X", "Y", "Z"])` |
| st.checkbox() | Create checkbox | Displays a checkbox for boolean input | `agree = st.checkbox("I agree to the terms")` |
| st.radio() | Create radio buttons | Displays radio buttons for single selection | `gender = st.radio("Gender", ["Male", "Female", "Other"])` |
| st.text_input() | Create text input | Displays a single-line text input widget | `name = st.text_input("Enter your name")` |
| st.text_area() | Create text area | Displays a multi-line text input widget | `description = st.text_area("Describe yourself")` |
| st.date_input() | Create date picker | Displays a date input widget | `date = st.date_input("Select a date")` |
| st.time_input() | Create time picker | Displays a time input widget | `time = st.time_input("Select a time")` |
| st.file_uploader() | Create file uploader | Displays a file upload widget | `file = st.file_uploader("Choose a file")` |
| st.color_picker() | Create color picker | Displays a color picker widget | `color = st.color_picker("Choose a color")` |
| st.expander() | Create expandable section | Creates a collapsible container | `with st.expander("See explanation"): st.write("Details here")` |
| st.tabs() | Create tabbed interface | Organizes content into tabs | `tab1, tab2 = st.tabs(["Tab 1", "Tab 2"])` |

---

| **Term** | **Definition** | **Relevance to Streamlit** |
| --- | --- | --- |
| Web Application | A program that runs on a web server and is accessed through a web browser | Streamlit allows developers to create web applications using Python |
| Data Visualization | The graphical representation of data and information | Streamlit provides various tools for creating interactive data visualizations |
| Rapid Prototyping | Quickly creating a working model of a product or concept | Streamlit enables fast development of functional prototypes for data applications |
| Interactive UI | A user interface that responds to user input in real-time | Streamlit offers components for building interactive elements in web apps |
| Data Science | The field of extracting knowledge and insights from data | Streamlit bridges the gap between data analysis and web development for data scientists |

---

## Related links

- [[Github repo for streamlit tutorial](https://github.com/RichardHightower/streamlit_tutorial)](https://github.com/RichardHightower/streamlit_tutorial)
- [[Official Streamlit documentation](https://docs.streamlit.io/)](https://docs.streamlit.io/)
- [[Streamlit Gallery](https://streamlit.io/gallery)](https://streamlit.io/gallery) - for inspiration and examples
- [[Article: Streamlit Part 3 - Form Validation Part 1](https://www.notion.so/Article-Streamlit-Part-3-Form-Validation-Part-1-13cd6bbdbbea8020ad11fb13b103119d?pvs=21)](https://www.notion.so/Article-Streamlit-Part-3-Form-Validation-Part-1-13cd6bbdbbea8020ad11fb13b103119d?pvs=21)
- [[Streamlit Part 2: Layouts, Components and Graphs](https://www.notion.so/Streamlit-Part-2-Layouts-Components-and-Graphs-137d6bbdbbea80d087c4ead0e0bee592?pvs=21)](https://www.notion.so/Streamlit-Part-2-Layouts-Components-and-Graphs-137d6bbdbbea80d087c4ead0e0bee592?pvs=21)
- [**[Part 1: Conversation about Streamlit while walking in the park](https://www.notion.so/Part-1-Conversation-about-Streamlit-while-walking-in-the-park-133d6bbdbbea81cf8195c8ccdb1ec17c?pvs=21)**](https://www.notion.so/Part-1-Conversation-about-Streamlit-while-walking-in-the-park-133d6bbdbbea81cf8195c8ccdb1ec17c?pvs=21)
- [[Article: Streamlit Part 4 - Form Validation Part 2](https://www.notion.so/Article-Streamlit-Part-4-Form-Validation-Part-2-140d6bbdbbea8006b975c2848f28e452?pvs=21)](https://www.notion.so/Article-Streamlit-Part-4-Form-Validation-Part-2-140d6bbdbbea8006b975c2848f28e452?pvs=21)

---

## About the Author

Rick Hightower is a seasoned software engineer and technology enthusiast with a passion for exploring cutting-edge tools in data science and web development. With years of experience in the tech industry, Rick enjoys simplifying complex processes and making technology accessible to developers of all skill levels.

An advocate for continuous learning, Rick shares his knowledge through articles and tutorials, helping others navigate the ever-evolving landscape of software development. His exploration of Streamlit's UI components demonstrates his commitment to empowering developers to create engaging and interactive applications.

When not coding or writing, Rick can be found at the gym, blending his love for fitness with technology, or engaging in thought-provoking conversations about the future of tech with fellow enthusiasts.

---

**Happy coding with Streamlit! If you have any questions or need more help, feel free to explore the [[official Streamlit documentation](https://docs.streamlit.io/)](https://docs.streamlit.io/) or reach out to the community.**

🚀 Exciting update on the Rick and Chris coding journey! 💻💪

Hey LinkedIn fam! Remember our dynamic duo, Rick and Chris? They're back at it, pumping iron and pumping out code! This time, they're diving deep into Streamlit to create some seriously cool UIs for their data engineering flows, AI projects, and ML models.

🏋️‍♂️ Between sets at the gym, these tech enthusiasts are flexing their coding muscles with Streamlit's powerful components. They're turning complex data into eye-catching visualizations faster than you can say "one more rep!"

🧠 Their latest article breaks down Streamlit's layout options, interactive elements, and graphing capabilities. It's a must-read for anyone looking to level up their data presentation game.

💡 Key takeaways:

- Streamlit simplifies the creation of responsive, interactive web apps for data projects
- You can craft impressive UIs with minimal Python code
- It's ideal for rapid prototyping and showcasing AI and ML models

🔗 Check out the full article to see how Rick and Chris are making data science look good (almost as good as their gym gains 😉).

Have you used Streamlit in your projects? Share your experiences below! And remember, whether you're lifting weights or coding, consistency is key! 💪💻 #DataScience #Streamlit #CodingAndFitness #TechInnovationon