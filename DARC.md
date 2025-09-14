
# DARC development workflow

<img width="423" height="431" alt="DARC-logo" src="https://github.com/user-attachments/assets/a266e80d-71c9-48c7-943d-fe5686710018" />


The **DARC** process (Document, Assess, Research, Code) is a cyclical, document-driven methodology designed to enable collaboration between data scientists (with expertise in machine learning, data science, and Python) and Kotlin/Java developers (with skills in clean code, Git, and software development practices) to build **SKaiNET**, a Kotlin-based machine learning framework. It supports iterative development, accommodates diverse skill sets, and ensures high-quality deliverables through structured documentation, systematic validation, and modern development practices.

## DARC Properties

- **Repetitive and Cyclical**: The process can be repeated multiple times to refine the framework.
- **Flexible Entry Points**: Teams can start at any phase (Document, Assess, Research, Code) based on project needs.
- **Minimum Requirement**: At least one full cycle must be completed to produce a viable delivery unit.
- **Restarts and Returns**: Teams can revisit earlier phases to incorporate new findings or requirements.
## 1. Document

The Document phase establishes a shared understanding through comprehensive, accessible documentation. It serves as the foundation for collaboration and ensures all team members, regardless of expertise, can contribute effectively.

### Objectives

- Create clear, structured documentation to guide development.
- Enable contributions from data scientists, ML engineers, and software developers.
- Ensure all claims are backed by research, data, or references.
### Activities

- **Write Documentation**:
    
    - Use the **Diátaxis (Divio) documentation system** to structure documentation into four types:        
        - **Tutorials**: Hands-on guides for new users (e.g., "Getting Started with SKaiNET").    
        - **How-to Guides**: Task-specific instructions (e.g., "Training a Model with SKaiNET").
        - **Explanations**: Conceptual overviews (e.g., "SKaiNET’s Architecture").            
        - **References**: API documentation and technical specifications.
    - Use **AsciiDoc** or **Markdown** for documentation-as-code, stored in the project repository.
        
- **Artifact Types**:    
    - Textual descriptions of features, goals, and architecture.        
    - Sample code snippets demonstrating SKaiNET’s usage.        
    - References to academic papers, datasets, or existing libraries.        
    - Links to external sources (e.g., research papers, blog posts).        
- **Tools**:    
    - **Antora** or **MkDocs** for generating documentation websites.        
    - **Git** for version-controlled documentation.        
    - **Kotlin Notebooks** for interactive ML documentation (convertible to Kotlin examples).
        
- **Best Practices**:    
    - Ensure documentation is concise, modular, and reusable.        
    - Validate statements with references to peer-reviewed papers, datasets, or benchmarks.
    - Use versioned documentation to align with framework releases.
### Deliverables

- A project wiki or website hosted on GitHub Pages.    
- Initial architecture diagrams (e.g., using Mermaid or PlantUML).    
- A "Getting Started" guide for SKaiNET.    
- A backlog of documented features and requirements.    

## 2. Assess

**The Assess phase** validates the outcomes of coding work against defined benchmarks, metrics, and requirements. It ensures SKaiNET’s implementations meet technical, performance, and quality standards before they are formalized in documentation or expanded further.

### Objectives

- Validate the correctness and efficiency of implemented features.
- Benchmark performance against predefined goals and competitor frameworks.
- Ensure results meet user and project requirements.
### Activities

- **Performance Testing**:
    - Measure training times, inference latency, and memory usage.
    - Compare results against baselines (e.g., KotlinDL, PyTorch).
- **Evaluation Metrics**:
    - Compute accuracy, precision, recall, F1-score, etc.
    - Validate consistency across platforms (JVM, Android, iOS, WebAssembly).
- **Quality Assurance**:
    - Cross-check results with prototype/reference implementations.
    - Perform regression testing to catch unexpected changes.
- **Decision Points**:
    - Approve results for documentation and release.
    - Loop back to Code or Research if metrics are not satisfactory.
### Deliverables
- Benchmark reports comparing SKaiNET outputs to goals and competitors.
- Validation summaries for accuracy, performance, and portability.
- Decision records documenting whether results are production-ready or need iteration.
## 3. Research

The Research phase focuses on exploring dependencies, existing solutions, and use cases to inform the framework’s design and implementation.

### Objectives

- Identify dependencies and gaps in existing ML frameworks.
- Evaluate market fit and technical feasibility.
- Define use cases and gather candidate datasets.
### Activities

- **Market Research**:
    - Analyze existing Kotlin-based ML libraries (e.g., **KotlinDL**, **Tribuo**) and Python-based frameworks (e.g., **TensorFlow**, **PyTorch**).
    - Identify pros and cons of each (ease of use, performance, interoperability).
- **Dependency Analysis**:
    - List required libraries (e.g., ND4J for numerical computing, Kotlinx.serialization for data handling).
    - Check compatibility with Kotlin Multiplatform for cross-platform support (Android, iOS, WebAssembly).
- **Benchmarking**:
    - Run tests on existing libraries for comparison (e.g., model training time, inference latency).
    - Define SKaiNET’s target performance benchmarks.
- **Use Case Definition**:
    - Identify target use cases (e.g., image classification, time-series forecasting).
    - Collect or curate datasets for testing (e.g., MNIST, CIFAR-10).
- **Prototyping**:
    - Test sample implementations in Kotlin to validate feasibility.
    - Experiment with WebAssembly for browser-based inference.
- **Tools**:
    - **Kotlin Notebooks** for prototyping ML models.

### Deliverables

- A report summarizing market research and competitor analysis.
- A list of dependencies and their versions.
- Prototype benchmarks and feasibility results.
- Defined use cases with sample datasets.
    
## 4. Code

The Code phase focuses on implementing the SKaiNET framework, adhering to modern software development practices and delivering production-ready artifacts.

### Objectives

- Produce clean, maintainable, and performant code.    
- Implement a robust development and release process.    
- Deliver libraries, models, and sample applications.   
### Activities

- **Development Process**:
    - Use a **Gitflow branching model** (main, develop, feature branches).
    - Enforce coding standards with:
        - **KtLint** for code formatting.
        - **Detekt** for static code analysis.
        - **Code of Conduct** to foster inclusive collaboration.
    - Write unit and integration tests using **JUnit** and **KotlinTest**.
- **CI/CD Pipelines**:
    - Set up pipelines with **GitHub Actions** for automated testing and deployment.
    - Publish libraries to **Maven Central** for Kotlin Multiplatform dependencies.
    - Publish Python-compatible modules to **PyPI** for data scientist accessibility.
- **Implementation**:    
    - Develop:
    - Create sample applications:
        - An Android app for mobile inference.
        - An iOS app via Kotlin Multiplatform.
        - A WebAssembly-based web app hosted on GitHub Pages.
- **Clean Code Practices**:   
    - Follow **SOLID** principles and Kotlin idioms (e.g., sealed classes, coroutines).        
    - Use meaningful variable names and modular designs.        
    - Document code inline using KDoc.      
### Deliverables

- Published artifacts on Maven Central, npm and PyPI.    
- A sample Android app demonstrating image classification.    
- A WebAssembly-based web app accessible via GitHub Pages.    
- Comprehensive test coverage  

## Delivery Unit

Each DARC cycle produces a delivery unit, which includes:

- **Documentation**: Updated tutorials, how-to guides, explanations, and API references.
    
- **Digital Artifacts**:    
    - Trained ML models (e.g., serialized neural networks).
    - Runtime environments for JVM, Android, iOS, and WebAssembly.        
    - Curated datasets for testing and benchmarking.        
    - Benchmark results comparing SKaiNET to competitors.
        
- **Release**:
    
    - Versioned releases on Maven Central and PyPI.
    - Sample applications published to app stores or GitHub Pages.

## Clean Code in the AI Era

- **Reference Implementation**: A minimal, well-documented Kotlin-based ML model (e.g., a linear regression model).
- **Implementation**: The full SKaiNET framework with modular, reusable components.
- **Sample Application**: Cross-platform apps showcasing SKaiNET’s capabilities.
- **Release Process**: Semantic versioning (e.g., v1.0.0) with automated release notes generated from Git commits.

## Tools and Technologies

- **Languages**: Kotlin Multiplatform  (primary), Python (for data scientist tools).
- **Build Tools**: Gradle for JVM/Android, Kotlin Multiplatform for cross-platform support.
- **CI/CD**: GitHub Actions for testing, building, and publishing.
- **Documentation**: Antora, MkDocs, AsciiDoc.
- **Testing and validation**: JUnit, KotlinTest, JMH, gradienttracer

## Example Workflow with Yolo8

1. **Research**:  Evaluate and test existing yolo8 implementations fo Yolo8 in Python and set baseground perfomance metrics.
2. **Code**: A CNN is integrated into SKaiNET-core, tested, and deployed to Maven Central.
3. **Assess**: Benchmarks confirm SKaiNET’s inference speed is within target goals and accuracy meets thresholds. Gradinttracer test confirms 
4. **Document**: Developers update API references, while data scientists write a tutorial on training and evaluation.
