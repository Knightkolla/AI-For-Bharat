# Design Document: CodeArchaeologist

## Overview

CodeArchaeologist is a serverless, AI-powered platform that transforms legacy code comprehension through intelligent analysis, visualization, and interactive learning. The system leverages AWS Bedrock's Claude Sonnet model to provide multi-dimensional code understanding including plain-language explanations, visual dependency mapping, security analysis, performance profiling, and collaborative annotation capabilities.

The architecture follows a serverless pattern with React frontend on EC2, Python Lambda backend, and AWS Bedrock for AI operations. All processing is ephemeral with no persistent code storage, ensuring security and privacy for sensitive codebases.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    User[User Browser] --> FE[React Frontend<br/>EC2 t3.micro]
    FE --> APIG[API Gateway]
    APIG --> LambdaRouter[Lambda Router]
    
    LambdaRouter --> IngestionLambda[Code Ingestion Lambda]
    LambdaRouter --> ExplanationLambda[Explanation Lambda]
    LambdaRouter --> ChatLambda[Chat Lambda]
    LambdaRouter --> DocGenLambda[Doc Generation Lambda]
    LambdaRouter --> AnalysisLambda[Analysis Lambda]
    LambdaRouter --> TranslationLambda[Translation Lambda]
    
    IngestionLambda --> Bedrock[AWS Bedrock<br/>Claude Sonnet]
    ExplanationLambda --> Bedrock
    ChatLambda --> Bedrock
    DocGenLambda --> Bedrock
    AnalysisLambda --> Bedrock
    TranslationLambda --> Bedrock
    
    IngestionLambda --> Parser[Language Parser<br/>Tree-sitter]
    AnalysisLambda --> Parser
    AnalysisLambda --> SecurityScanner[Security Scanner]
    AnalysisLambda --> PerfAnalyzer[Performance Analyzer]
    
    FE --> VisEngine[Visualization Engine<br/>D3.js/Cytoscape]
```

### Component Architecture

The system is organized into distinct layers:

1. **Presentation Layer**: React frontend with visualization components
2. **API Layer**: AWS API Gateway with request routing and validation
3. **Service Layer**: Python Lambda functions for business logic
4. **AI Layer**: AWS Bedrock integration for LLM operations
5. **Analysis Layer**: Static analysis tools (Tree-sitter, security scanners)

### Session Management

Sessions are ephemeral and stored in Lambda execution context:
- Session ID generated on code upload
- Session data includes: code content, AST, conversation history, annotations
- Maximum session duration: 15 minutes
- Token budget: 10,000 tokens per session
- Automatic cleanup on session expiry or explicit termination

## Components and Interfaces

### 1. Code Ingestion Service

**Responsibility**: Accept, validate, and parse uploaded code

**Interface**:
```python
class CodeIngestionService:
    def ingest_code(self, content: str, source_type: str) -> IngestionResult:
        """
        Ingest code from paste or file upload
        
        Args:
            content: Raw code content or base64 encoded zip
            source_type: "paste" or "zip"
            
        Returns:
            IngestionResult with session_id, language, parsed_ast, metadata
            
        Raises:
            ValidationError: If size > 5MB or tokens > 10k
            UnsupportedLanguageError: If language not in supported list
        """
        pass
    
    def detect_language(self, content: str, filename: str = None) -> str:
        """Detect programming language from content and filename"""
        pass
    
    def parse_code(self, content: str, language: str) -> AST:
        """Parse code into Abstract Syntax Tree using Tree-sitter"""
        pass
    
    def extract_zip(self, zip_content: bytes) -> Dict[str, str]:
        """Extract zip file and return file_path -> content mapping"""
        pass
```

**Implementation Details**:
- Use Tree-sitter for language-agnostic parsing
- Support grammars: Python, JavaScript, Java, C, C++, PHP, COBOL
- Token counting via tiktoken (cl100k_base encoding)
- Zip extraction with security checks (no path traversal, size limits)

### 2. AI Explanation Engine

**Responsibility**: Generate plain-language explanations using AWS Bedrock

**Interface**:
```python
class AIExplanationEngine:
    def generate_overview(self, ast: AST, skill_level: str) -> str:
        """Generate high-level codebase overview"""
        pass
    
    def explain_section(self, code_section: str, context: str, skill_level: str) -> str:
        """Explain specific code section with context"""
        pass
    
    def answer_question(self, question: str, code_context: str, 
                       conversation_history: List[Message], skill_level: str) -> str:
        """Answer user question with conversation context"""
        pass
    
    def adapt_to_skill_level(self, explanation: str, skill_level: str) -> str:
        """Adjust explanation complexity based on skill level"""
        pass
```

**Bedrock Integration**:
- Model: anthropic.claude-3-sonnet-20240229-v1:0
- Region: ap-south-1 (Mumbai)
- Max tokens: 4096 per response
- Temperature: 0.3 (balanced creativity/consistency)
- System prompt includes skill level adaptation instructions

**Skill Level Prompts**:
- **Beginner**: "Explain like I'm learning to code. Use simple terms, avoid jargon, provide analogies."
- **Intermediate**: "Explain with moderate technical depth. Assume familiarity with basic concepts and common patterns."
- **Advanced**: "Provide technical analysis with architectural insights, performance considerations, and design patterns."

### 3. Chat Interface Service

**Responsibility**: Manage conversational Q&A with context preservation

**Interface**:
```python
class ChatInterfaceService:
    def process_message(self, session_id: str, message: str) -> ChatResponse:
        """Process user message and return AI response"""
        pass
    
    def get_conversation_history(self, session_id: str) -> List[Message]:
        """Retrieve conversation history for session"""
        pass
    
    def manage_token_budget(self, session_id: str) -> None:
        """Summarize old messages if approaching token limit"""
        pass
    
    def clear_session(self, session_id: str) -> None:
        """Clear all session data"""
        pass
```

**Context Management**:
- Store last 10 messages in full
- Summarize older messages when token count > 8000
- Include relevant code snippets in context (max 500 lines)
- Prioritize recent context over older context

### 4. Documentation Generator

**Responsibility**: Create README.md and inline comments

**Interface**:
```python
class DocumentationGenerator:
    def generate_readme(self, ast: AST, analysis: CodeAnalysis) -> str:
        """Generate comprehensive README.md"""
        pass
    
    def generate_inline_comments(self, code: str, ast: AST) -> str:
        """Add explanatory comments to code"""
        pass
    
    def identify_key_components(self, ast: AST) -> List[Component]:
        """Identify functions, classes, modules to document"""
        pass
    
    def generate_usage_examples(self, ast: AST) -> List[str]:
        """Generate code usage examples"""
        pass
```

**README Structure**:
1. Project Overview
2. Architecture & Structure
3. Key Components
4. Dependencies
5. Usage Examples
6. Setup Instructions (if detectable)

**Comment Generation**:
- Function-level: Purpose, parameters, return values, side effects
- Complex logic: Step-by-step explanation
- Algorithms: Time/space complexity
- Edge cases: Special handling notes

### 5. Dependency Mapper

**Responsibility**: Generate visual dependency graphs

**Interface**:
```python
class DependencyMapper:
    def build_dependency_graph(self, ast: AST) -> DependencyGraph:
        """Build graph of all code dependencies"""
        pass
    
    def identify_imports(self, ast: AST) -> List[Import]:
        """Extract import/include statements"""
        pass
    
    def identify_function_calls(self, ast: AST) -> List[FunctionCall]:
        """Extract function call relationships"""
        pass
    
    def identify_inheritance(self, ast: AST) -> List[Inheritance]:
        """Extract class inheritance relationships"""
        pass
    
    def detect_circular_dependencies(self, graph: DependencyGraph) -> List[Cycle]:
        """Find circular dependency chains"""
        pass
    
    def calculate_coupling(self, graph: DependencyGraph) -> Dict[str, float]:
        """Calculate coupling metrics for components"""
        pass
```

**Graph Data Structure**:
```python
class DependencyGraph:
    nodes: List[Node]  # Components (modules, classes, functions)
    edges: List[Edge]  # Dependencies with type and strength
    
class Node:
    id: str
    name: str
    type: str  # "module", "class", "function"
    complexity: int
    lines_of_code: int
    
class Edge:
    source: str
    target: str
    type: str  # "import", "call", "inherit", "data_flow"
    strength: int  # Number of references
```

**Visualization Format**:
- Export as JSON for D3.js/Cytoscape rendering
- Color coding: imports (blue), calls (green), inheritance (purple), data flow (orange)
- Node size proportional to complexity
- Edge thickness proportional to coupling strength

### 6. Code Smell Detector

**Responsibility**: Identify code quality issues and suggest refactorings

**Interface**:
```python
class CodeSmellDetector:
    def detect_smells(self, ast: AST, code: str) -> List[CodeSmell]:
        """Detect all code smells"""
        pass
    
    def detect_long_methods(self, ast: AST) -> List[CodeSmell]:
        """Find methods exceeding 50 lines"""
        pass
    
    def detect_large_classes(self, ast: AST) -> List[CodeSmell]:
        """Find classes exceeding 500 lines or 20 methods"""
        pass
    
    def detect_duplicate_code(self, ast: AST) -> List[CodeSmell]:
        """Find duplicate code blocks (>6 lines)"""
        pass
    
    def calculate_cyclomatic_complexity(self, function_ast: AST) -> int:
        """Calculate McCabe cyclomatic complexity"""
        pass
    
    def generate_refactoring_suggestion(self, smell: CodeSmell) -> RefactoringSuggestion:
        """Generate concrete refactoring with before/after examples"""
        pass
    
    def calculate_quality_score(self, smells: List[CodeSmell], metrics: CodeMetrics) -> int:
        """Calculate overall quality score (0-100)"""
        pass
```

**Code Smell Types**:
- Long Method (>50 lines)
- Large Class (>500 lines or >20 methods)
- Long Parameter List (>5 parameters)
- Duplicate Code (>6 similar lines)
- Complex Conditional (>3 nested levels)
- High Cyclomatic Complexity (>10)
- Dead Code (unreachable statements)
- Magic Numbers (unexplained constants)

**Severity Levels**:
- Critical: Security issues, major bugs
- High: Significant maintainability problems
- Medium: Code smells affecting readability
- Low: Minor style issues

### 7. Security Vulnerability Scanner

**Responsibility**: Identify security vulnerabilities

**Interface**:
```python
class SecurityScanner:
    def scan_vulnerabilities(self, ast: AST, code: str, language: str) -> List[Vulnerability]:
        """Scan for all security vulnerabilities"""
        pass
    
    def detect_sql_injection(self, ast: AST) -> List[Vulnerability]:
        """Find SQL injection vulnerabilities"""
        pass
    
    def detect_xss(self, ast: AST) -> List[Vulnerability]:
        """Find XSS vulnerabilities"""
        pass
    
    def detect_hardcoded_secrets(self, code: str) -> List[Vulnerability]:
        """Find hardcoded passwords, API keys, tokens"""
        pass
    
    def detect_insecure_crypto(self, ast: AST) -> List[Vulnerability]:
        """Find weak cryptography usage"""
        pass
    
    def check_dependencies(self, imports: List[str], language: str) -> List[Vulnerability]:
        """Check for vulnerable dependencies (CVE database)"""
        pass
    
    def generate_remediation(self, vulnerability: Vulnerability) -> Remediation:
        """Generate fix guidance with secure code examples"""
        pass
```

**OWASP Top 10 Coverage**:
1. Injection (SQL, Command, LDAP)
2. Broken Authentication
3. Sensitive Data Exposure
4. XML External Entities (XXE)
5. Broken Access Control
6. Security Misconfiguration
7. Cross-Site Scripting (XSS)
8. Insecure Deserialization
9. Using Components with Known Vulnerabilities
10. Insufficient Logging & Monitoring

**Pattern Matching**:
- Regex patterns for common vulnerabilities
- AST analysis for data flow tracking
- Taint analysis for input validation
- Entropy analysis for secret detection

### 8. Performance Analyzer

**Responsibility**: Identify performance bottlenecks

**Interface**:
```python
class PerformanceAnalyzer:
    def analyze_performance(self, ast: AST) -> PerformanceReport:
        """Generate comprehensive performance analysis"""
        pass
    
    def calculate_time_complexity(self, function_ast: AST) -> str:
        """Estimate Big O time complexity"""
        pass
    
    def detect_nested_loops(self, ast: AST) -> List[PerformanceIssue]:
        """Find nested loops indicating O(n²) or worse"""
        pass
    
    def detect_inefficient_algorithms(self, ast: AST) -> List[PerformanceIssue]:
        """Find inefficient patterns (linear search, bubble sort, etc.)"""
        pass
    
    def detect_n_plus_one_queries(self, ast: AST) -> List[PerformanceIssue]:
        """Find N+1 query problems in database code"""
        pass
    
    def detect_memory_issues(self, ast: AST) -> List[PerformanceIssue]:
        """Find potential memory leaks and excessive allocations"""
        pass
    
    def generate_optimization_suggestion(self, issue: PerformanceIssue) -> Optimization:
        """Generate optimization with complexity improvement"""
        pass
```

**Complexity Detection**:
- O(1): Direct access, simple operations
- O(log n): Binary search, balanced tree operations
- O(n): Single loops, linear scans
- O(n log n): Efficient sorting (merge sort, quick sort)
- O(n²): Nested loops, bubble sort
- O(2ⁿ): Recursive without memoization

**Performance Patterns**:
- Inefficient string concatenation in loops
- Repeated list/array traversals
- Missing database indexes
- Synchronous I/O in loops
- Large object copying
- Unnecessary object creation

### 9. Code Translator

**Responsibility**: Translate code between programming languages

**Interface**:
```python
class CodeTranslator:
    def translate_code(self, code: str, source_lang: str, target_lang: str) -> TranslationResult:
        """Translate code from source to target language"""
        pass
    
    def generate_side_by_side(self, original: str, translated: str) -> str:
        """Create side-by-side comparison"""
        pass
    
    def add_translation_comments(self, translated_code: str, differences: List[Difference]) -> str:
        """Add comments explaining language differences"""
        pass
    
    def identify_incompatibilities(self, source_lang: str, target_lang: str, ast: AST) -> List[Incompatibility]:
        """Find features that don't translate directly"""
        pass
```

**Translation Strategy**:
1. Parse source code to AST
2. Map AST nodes to target language constructs
3. Generate idiomatic target language code
4. Add comments for non-obvious translations
5. Highlight manual review areas

**Language-Specific Mappings**:
- COBOL → Python: PERFORM → functions, PICTURE → data types
- PHP → JavaScript: $ variables → const/let, arrays → objects
- C → Java: pointers → references, malloc → new
- Python → TypeScript: dynamic typing → type annotations

### 10. Learning Path Generator

**Responsibility**: Create personalized code exploration paths

**Interface**:
```python
class LearningPathGenerator:
    def generate_path(self, ast: AST, skill_level: str) -> LearningPath:
        """Generate recommended reading order"""
        pass
    
    def identify_entry_points(self, ast: AST) -> List[EntryPoint]:
        """Find main functions, API endpoints, CLI entry points"""
        pass
    
    def calculate_complexity_score(self, component: Component) -> int:
        """Calculate learning difficulty (1-10)"""
        pass
    
    def estimate_time(self, component: Component) -> int:
        """Estimate minutes to understand component"""
        pass
    
    def group_related_components(self, components: List[Component]) -> List[Module]:
        """Group components into logical learning modules"""
        pass
```

**Path Generation Algorithm**:
1. Identify entry points (main, API routes, CLI commands)
2. Build dependency graph
3. Topological sort with complexity weighting
4. Group related components into modules
5. Adjust order based on skill level
6. Add estimated time for each component

**Complexity Factors**:
- Lines of code
- Cyclomatic complexity
- Number of dependencies
- Depth in call graph
- Use of advanced language features

### 11. Annotation System

**Responsibility**: Manage collaborative code annotations

**Interface**:
```python
class AnnotationSystem:
    def create_annotation(self, session_id: str, line_start: int, line_end: int, 
                         content: str, author: str) -> Annotation:
        """Create new annotation"""
        pass
    
    def get_annotations(self, session_id: str) -> List[Annotation]:
        """Retrieve all annotations for session"""
        pass
    
    def generate_shareable_link(self, session_id: str) -> str:
        """Generate shareable link with 7-day expiry"""
        pass
    
    def export_annotated_code(self, session_id: str, format: str) -> bytes:
        """Export as HTML or PDF"""
        pass
```

**Annotation Storage**:
- Stored in DynamoDB with 7-day TTL
- Structure: session_id, line_range, content, author, timestamp
- Shareable links use short UUID (8 characters)
- Export includes syntax highlighting and annotations

### 12. Natural Language Query Processor

**Responsibility**: Process natural language queries about code

**Interface**:
```python
class NLQueryProcessor:
    def process_query(self, query: str, ast: AST, code: str) -> QueryResult:
        """Process natural language query"""
        pass
    
    def extract_intent(self, query: str) -> Intent:
        """Determine query intent (find, explain, trace, etc.)"""
        pass
    
    def find_relevant_code(self, intent: Intent, ast: AST) -> List[CodeSection]:
        """Find code sections matching intent"""
        pass
    
    def trace_execution_path(self, start: str, end: str, ast: AST) -> ExecutionPath:
        """Trace data/control flow between components"""
        pass
    
    def rank_results(self, results: List[CodeSection], query: str) -> List[CodeSection]:
        """Rank results by relevance"""
        pass
```

**Query Intent Types**:
- **Find**: "where is authentication", "find error handling"
- **Explain**: "how does login work", "what does this function do"
- **Trace**: "how does data flow from X to Y"
- **List**: "show all API endpoints", "list database queries"
- **Compare**: "difference between X and Y"

**Relevance Ranking**:
- Keyword matching (TF-IDF)
- Semantic similarity (embeddings)
- Code structure importance (entry points ranked higher)
- User interaction history (within session)

## Data Models

### Session

```python
class Session:
    session_id: str
    created_at: datetime
    expires_at: datetime
    skill_level: str  # "beginner", "intermediate", "advanced"
    code_content: str
    language: str
    ast: AST
    token_count: int
    conversation_history: List[Message]
    annotations: List[Annotation]
    bookmarks: List[Bookmark]
```

### IngestionResult

```python
class IngestionResult:
    session_id: str
    language: str
    file_count: int
    total_lines: int
    token_count: int
    ast: AST
    entry_points: List[str]
    dependencies: List[str]
```

### CodeAnalysis

```python
class CodeAnalysis:
    overview: str
    components: List[Component]
    dependency_graph: DependencyGraph
    code_smells: List[CodeSmell]
    vulnerabilities: List[Vulnerability]
    performance_issues: List[PerformanceIssue]
    quality_score: int
    complexity_metrics: ComplexityMetrics
```

### Component

```python
class Component:
    name: str
    type: str  # "module", "class", "function"
    file_path: str
    line_start: int
    line_end: int
    complexity: int
    dependencies: List[str]
    description: str
```

### CodeSmell

```python
class CodeSmell:
    type: str
    severity: str  # "critical", "high", "medium", "low"
    file_path: str
    line_start: int
    line_end: int
    description: str
    refactoring_suggestion: RefactoringSuggestion
```

### Vulnerability

```python
class Vulnerability:
    type: str
    owasp_category: str
    severity: str  # "critical", "high", "medium", "low", "info"
    file_path: str
    line_start: int
    line_end: int
    description: str
    cwe_id: str
    remediation: Remediation
```

### PerformanceIssue

```python
class PerformanceIssue:
    type: str
    severity: str
    file_path: str
    line_start: int
    line_end: int
    current_complexity: str  # Big O notation
    description: str
    optimization: Optimization
```

### LearningPath

```python
class LearningPath:
    modules: List[LearningModule]
    total_estimated_time: int  # minutes
    skill_level: str
    
class LearningModule:
    name: str
    components: List[Component]
    estimated_time: int
    order: int
    prerequisites: List[str]
```

### Annotation

```python
class Annotation:
    id: str
    session_id: str
    line_start: int
    line_end: int
    content: str  # Rich text (HTML)
    author: str
    created_at: datetime
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Code Ingestion Validation

*For any* valid code input (pasted or zipped), the Code_Ingestion_Service should accept and successfully parse it, returning a valid session with identified language and AST.

**Validates: Requirements 1.1, 1.2, 1.5**

### Property 2: Size and Token Limit Enforcement

*For any* code input exceeding 5MB or 10,000 tokens, the system should reject it with a clear error message indicating the specific limit violated.

**Validates: Requirements 1.3, 1.4**

### Property 3: Language Support Coverage

*For any* code written in Python, JavaScript, Java, C, C++, PHP, or COBOL, the system should correctly identify the language and proceed with full analysis capabilities.

**Validates: Requirements 1.6, 10.1-10.8**

### Property 4: Unsupported Language Rejection

*For any* code in an unsupported programming language, the system should reject the submission and provide a list of supported languages.

**Validates: Requirements 1.7**

### Property 5: Session Lifecycle Management

*For any* code ingestion, the system should create an ephemeral session that is completely cleaned up (all code content and analysis results removed from memory) when the session ends.

**Validates: Requirements 1.8, 3.5, 9.1, 9.2**

### Property 6: AI Explanation Generation

*For any* successfully ingested code, the AI_Explanation_Engine should generate a non-empty high-level overview identifying key functions, classes, and dependencies.

**Validates: Requirements 2.1, 2.3, 2.5**

### Property 7: Conversation Context Preservation

*For any* sequence of chat messages within an active session, the Chat_Interface should maintain all previous questions and answers in the conversation history and include relevant code context in each request.

**Validates: Requirements 3.1, 3.2, 3.3, 3.4**

### Property 8: Token Budget Management

*For any* session approaching the 10,000 token limit, the Chat_Interface should automatically summarize earlier context to stay within the limit while preserving recent interactions.

**Validates: Requirements 3.6**

### Property 9: Documentation Generation Completeness

*For any* code with functions, the Documentation_Generator should produce a README.md containing purpose, structure, dependencies, and usage sections, with at least 80% of functions having meaningful descriptions.

**Validates: Requirements 4.1, 4.2, 4.5, 4.6**

### Property 10: Inline Comment Addition

*For any* code with functions and complex logic blocks, the Documentation_Generator should add explanatory inline comments that are preserved in the output.

**Validates: Requirements 4.3**

### Property 11: Skill Level Adaptation

*For any* explanation generated at a specific skill level (Beginner/Intermediate/Advanced), the output should reflect appropriate complexity - Beginner using simple terminology, Intermediate using moderate technical depth, and Advanced using technical terminology and architectural insights.

**Validates: Requirements 5.2, 5.3, 5.4**

### Property 12: Ephemeral State Management

*For any* session, the backend should maintain state in memory without writing to persistent storage, and all state should be cleared when the session terminates.

**Validates: Requirements 6.4, 9.1, 9.2**

### Property 13: Error Message Clarity

*For any* error condition encountered during processing, the system should provide a clear, user-friendly error message with recovery guidance.

**Validates: Requirements 8.5**

### Property 14: Code Privacy Protection

*For any* code processed by the system, no code content should appear in logs or persistent storage, ensuring complete privacy.

**Validates: Requirements 9.4**

### Property 15: Session Isolation

*For any* two concurrent sessions, data from one session should never be accessible or visible in the other session, preventing cross-session data leakage.

**Validates: Requirements 9.5**

### Property 16: Dependency Graph Generation

*For any* code with module, class, or function dependencies, the system should generate a dependency graph structure with nodes and edges, correctly identifying circular dependencies if present.

**Validates: Requirements 11.1, 11.5**

### Property 17: Dependency Graph Export

*For any* generated dependency graph, the system should support exporting it as valid SVG or PNG format files.

**Validates: Requirements 11.7**

### Property 18: Code Smell Detection and Reporting

*For any* code analyzed, the system should detect common code smells (long methods, large classes, duplicate code, complex conditionals), rank them by severity, provide specific line numbers, generate refactoring suggestions, and calculate an overall quality score (0-100).

**Validates: Requirements 12.1, 12.2, 12.3, 12.4, 12.7**

### Property 19: Cyclomatic Complexity Calculation

*For any* function in the analyzed code, the system should calculate its cyclomatic complexity and highlight functions exceeding a threshold of 10.

**Validates: Requirements 12.5**

### Property 20: Duplicate Code Detection

*For any* code containing duplicate blocks (>6 lines), the system should identify all instances and suggest extraction into reusable functions.

**Validates: Requirements 12.6**

### Property 21: Git History Analysis

*For any* code uploaded with Git history (.git folder), the system should analyze commit patterns, identify frequently modified files, calculate code churn metrics, identify bug-prone areas, and generate a timeline visualization.

**Validates: Requirements 13.1, 13.2, 13.3, 13.4, 13.5**

### Property 22: Legacy Pattern Inference

*For any* code without Git history, the system should analyze code structure to infer legacy patterns and estimate code age based on syntax and patterns.

**Validates: Requirements 13.6**

### Property 23: Learning Path Generation

*For any* codebase, the system should generate a learning path that starts with entry points, groups related components into logical modules, provides time estimates for each component, and adjusts complexity ordering based on skill level.

**Validates: Requirements 14.1, 14.2, 14.3, 14.5, 14.6**

### Property 24: Code Translation with Logic Preservation

*For any* code translated between supported languages, the translated code should preserve the original logic, include comments explaining language-specific idioms, suggest modern equivalents for legacy code, provide explanations for incompatible features, and highlight sections requiring manual review.

**Validates: Requirements 15.1, 15.2, 15.4, 15.5, 15.6, 15.7**

### Property 25: Translation Side-by-Side Display

*For any* completed translation, the system should display both original and translated code in a side-by-side comparison format.

**Validates: Requirements 15.3**

### Property 26: Annotation Management

*For any* annotation created, the system should attach it to the specified line range, preserve rich text formatting, generate a shareable link with 7-day expiry, display code with annotations when the link is accessed, highlight annotated sections, and support export as HTML or PDF.

**Validates: Requirements 16.1, 16.2, 16.3, 16.4, 16.5, 16.6, 16.7**

### Property 27: Security Vulnerability Detection and Reporting

*For any* code analyzed, the system should scan for common security vulnerabilities (SQL injection, XSS, hardcoded credentials, insecure cryptography), categorize them by OWASP Top 10, provide severity ratings, explain security risks, check for outdated dependencies with CVEs, generate a security report, and provide secure code examples for fixes.

**Validates: Requirements 17.1, 17.2, 17.3, 17.4, 17.5, 17.6, 17.7**

### Property 28: Performance Bottleneck Detection and Reporting

*For any* code analyzed, the system should identify performance bottlenecks (nested loops, inefficient algorithms), estimate time complexity (Big O), highlight code with quadratic or worse complexity, suggest optimized alternatives, identify N+1 query problems, flag memory leaks, and provide a performance score.

**Validates: Requirements 18.1, 18.2, 18.3, 18.4, 18.5, 18.6, 18.7**

### Property 29: API and Integration Documentation

*For any* code with external dependencies, the system should identify all API calls and third-party libraries, document endpoints and methods, identify deprecated APIs, link to official documentation, show request/response patterns, identify version information, and generate an integration map.

**Validates: Requirements 19.1, 19.2, 19.3, 19.4, 19.5, 19.6, 19.7**

### Property 30: Natural Language Query Processing

*For any* natural language question about the code, the system should interpret the intent, identify relevant code sections, trace execution paths for flow queries, request clarification for ambiguous queries, provide code snippets with explanations, and rank multiple results by relevance.

**Validates: Requirements 20.1, 20.2, 20.3, 20.4, 20.5, 20.6**

## Error Handling

### Error Categories

1. **Validation Errors**
   - File size exceeds 5MB
   - Token count exceeds 10,000
   - Unsupported file format
   - Unsupported programming language
   - Invalid zip file structure

2. **Processing Errors**
   - Parse errors (syntax errors in code)
   - AST generation failures
   - Language detection failures
   - Timeout errors (>15 seconds)

3. **External Service Errors**
   - AWS Bedrock API errors
   - Rate limiting errors
   - Network connectivity errors
   - Authentication/authorization errors

4. **Resource Errors**
   - Lambda memory exhaustion
   - Session expiration
   - Token budget exhaustion

### Error Handling Strategy

**Validation Errors**:
- Return HTTP 400 with specific error message
- Include details about limit violated and current value
- Provide guidance on how to fix (e.g., "reduce file size to under 5MB")

**Processing Errors**:
- Return HTTP 422 with error details
- For parse errors: highlight problematic code section
- For timeouts: suggest breaking code into smaller chunks
- Log error details for debugging (without code content)

**External Service Errors**:
- Implement exponential backoff retry (1 retry with 2-second delay)
- Return HTTP 503 if service unavailable after retry
- Provide user-friendly message: "AI service temporarily unavailable, please try again"
- Fall back to basic static analysis if Bedrock unavailable

**Resource Errors**:
- For memory issues: implement streaming processing where possible
- For session expiration: return HTTP 410 with "session expired" message
- For token budget: automatically summarize and continue

### Error Response Format

```json
{
  "error": {
    "code": "FILE_TOO_LARGE",
    "message": "Uploaded file exceeds the 5MB limit",
    "details": {
      "current_size": "7.2MB",
      "max_size": "5MB"
    },
    "recovery": "Please reduce the file size or upload a smaller portion of the codebase"
  }
}
```

### Graceful Degradation

When AI services are unavailable:
- Fall back to static analysis using Tree-sitter
- Provide basic code structure information
- Disable features requiring LLM (explanations, translations)
- Display notice: "Advanced AI features temporarily unavailable"

## Testing Strategy

### Dual Testing Approach

CodeArchaeologist requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Verify specific examples, edge cases, and error conditions
- Specific code samples with known outputs
- Edge cases (empty files, single-line files, maximum size files)
- Error conditions (invalid syntax, unsupported languages)
- Integration points between components
- Mock external services (AWS Bedrock, Tree-sitter)

**Property Tests**: Verify universal properties across all inputs
- Generate random valid code in each supported language
- Generate random invalid inputs (oversized, malformed)
- Generate random session sequences
- Test properties hold for 100+ iterations per test
- Each property test references its design document property

### Property-Based Testing Configuration

**Framework**: Use Hypothesis (Python) for property-based testing

**Configuration**:
- Minimum 100 iterations per property test
- Deadline: 15 seconds per test case
- Seed: Fixed for reproducibility in CI/CD
- Shrinking: Enabled to find minimal failing examples

**Test Tagging**:
Each property test must include a comment tag:
```python
# Feature: code-archaeologist, Property 1: Code Ingestion Validation
@given(st.text(min_size=1, max_size=1000))
def test_code_ingestion_validation(code_input):
    # Test implementation
    pass
```

### Test Coverage by Component

**Code Ingestion Service**:
- Unit tests: Valid paste, valid zip, oversized file, invalid zip, each supported language
- Property tests: Property 1 (validation), Property 2 (limits), Property 3 (language support), Property 4 (rejection)

**AI Explanation Engine**:
- Unit tests: Simple function explanation, class explanation, Bedrock error handling
- Property tests: Property 6 (explanation generation), Property 11 (skill adaptation)

**Chat Interface**:
- Unit tests: Single message, multi-turn conversation, session expiry
- Property tests: Property 7 (context preservation), Property 8 (token management)

**Documentation Generator**:
- Unit tests: Simple function documentation, complex class documentation
- Property tests: Property 9 (completeness), Property 10 (inline comments)

**Dependency Mapper**:
- Unit tests: Simple imports, circular dependencies, export formats
- Property tests: Property 16 (graph generation), Property 17 (export)

**Code Smell Detector**:
- Unit tests: Long method detection, duplicate code detection
- Property tests: Property 18 (detection and reporting), Property 19 (complexity), Property 20 (duplicates)

**Security Scanner**:
- Unit tests: SQL injection detection, XSS detection, hardcoded secrets
- Property tests: Property 27 (vulnerability detection and reporting)

**Performance Analyzer**:
- Unit tests: Nested loop detection, complexity calculation
- Property tests: Property 28 (bottleneck detection and reporting)

**Code Translator**:
- Unit tests: Python to JavaScript, COBOL to Python
- Property tests: Property 24 (translation with logic preservation), Property 25 (display)

**Learning Path Generator**:
- Unit tests: Simple codebase path, complex codebase path
- Property tests: Property 23 (path generation)

**Annotation System**:
- Unit tests: Create annotation, export HTML, link expiry
- Property tests: Property 26 (annotation management)

**NL Query Processor**:
- Unit tests: "where is X" query, "how does X work" query
- Property tests: Property 30 (query processing)

**Session Management**:
- Unit tests: Session creation, session cleanup, concurrent sessions
- Property tests: Property 5 (lifecycle), Property 12 (ephemeral state), Property 15 (isolation)

**Security and Privacy**:
- Unit tests: Log inspection, storage inspection
- Property tests: Property 14 (privacy protection)

### Integration Testing

**End-to-End Flows**:
1. Upload code → Generate explanation → Ask questions → Download documentation
2. Upload code → View dependency graph → Identify code smells → Get refactoring suggestions
3. Upload code → Scan security → View vulnerabilities → Get remediation
4. Upload code → Generate learning path → Follow path → Bookmark sections
5. Upload code → Translate to another language → Compare side-by-side

**External Service Integration**:
- AWS Bedrock integration tests (with real API calls in staging)
- Tree-sitter parser tests for each language
- DynamoDB annotation storage tests

### Performance Testing

**Load Testing**:
- 100 concurrent sessions
- Sustained load for 30 minutes
- Measure response times, error rates, resource usage

**Stress Testing**:
- Maximum file size (5MB)
- Maximum token count (10,000)
- Complex codebases (1000+ files)
- Deep dependency graphs (100+ nodes)

**Performance Benchmarks**:
- 500 lines of code: <15 seconds for initial analysis
- Dependency graph generation: <5 seconds
- Code smell detection: <10 seconds
- Security scan: <10 seconds
- Translation: <20 seconds

### Test Data Generation

**Synthetic Code Generation**:
- Use Hypothesis strategies to generate valid code
- Language-specific generators for each supported language
- Generate code with known properties (e.g., circular dependencies, code smells)

**Real-World Code Samples**:
- Open-source projects in each supported language
- Legacy codebases (COBOL, old PHP)
- Known vulnerable code samples (OWASP test cases)

### Continuous Integration

**CI/CD Pipeline**:
1. Run unit tests on every commit
2. Run property tests on every PR
3. Run integration tests on merge to main
4. Run performance tests nightly
5. Deploy to staging on successful tests
6. Manual approval for production deployment

**Test Metrics**:
- Code coverage: >80% for all components
- Property test iterations: 100+ per test
- Integration test success rate: >95%
- Performance benchmark compliance: 100%

## Deployment Architecture

### Infrastructure

**Frontend**:
- AWS EC2 t3.micro instance
- Ubuntu 22.04 LTS
- Nginx reverse proxy
- React SPA served as static files
- Auto-scaling: Manual (start with 1 instance)

**Backend**:
- AWS Lambda functions (Python 3.11)
- Memory: 1024MB per function
- Timeout: 15 seconds
- Concurrent executions: 100
- API Gateway REST API
- No VPC (public internet access)

**AI Services**:
- AWS Bedrock (Claude Sonnet)
- Region: ap-south-1 (Mumbai)
- On-demand pricing
- No provisioned throughput

**Storage**:
- DynamoDB for annotations (7-day TTL)
- No persistent code storage
- CloudWatch Logs for monitoring

### Cost Optimization

**Target Budget**: $15-25/month

**Cost Breakdown**:
- EC2 t3.micro: ~$7.50/month (730 hours)
- Lambda: ~$5/month (100K requests, 1GB memory)
- API Gateway: ~$3.50/month (100K requests)
- Bedrock: ~$5-10/month (variable based on usage)
- DynamoDB: ~$1/month (minimal storage with TTL)
- Data transfer: ~$1/month
- CloudWatch: ~$1/month

**Optimization Strategies**:
- Use Lambda for compute-heavy tasks (avoid EC2 scaling)
- Implement aggressive caching for repeated queries
- Use Bedrock efficiently (batch requests, optimize prompts)
- Set DynamoDB to on-demand pricing
- Use CloudFront CDN for static assets (free tier)
- Implement request throttling to prevent abuse

### Monitoring and Observability

**Metrics**:
- Request count and error rate
- Response time (p50, p95, p99)
- Lambda invocation count and duration
- Bedrock API call count and latency
- Session count and duration
- Token usage per session

**Alarms**:
- Error rate >5% for 5 minutes
- Response time p95 >20 seconds
- Lambda concurrent executions >80
- Bedrock throttling errors
- Cost exceeds $30/month

**Logging**:
- CloudWatch Logs for all Lambda functions
- Structured JSON logging
- Log levels: ERROR, WARN, INFO, DEBUG
- No code content in logs (privacy)
- Request ID tracking for debugging

### Security

**Authentication**:
- No user authentication for MVP
- Rate limiting by IP address (100 requests/hour)
- CAPTCHA for abuse prevention

**Authorization**:
- IAM roles for Lambda functions
- Least privilege principle
- No hardcoded credentials

**Data Protection**:
- HTTPS/TLS for all communications
- No persistent code storage
- Session data encrypted in memory
- Annotations encrypted at rest (DynamoDB)

**Network Security**:
- API Gateway throttling (1000 requests/second)
- WAF rules for common attacks
- CORS configuration for frontend domain only

### Disaster Recovery

**Backup**:
- No code backups (ephemeral by design)
- DynamoDB point-in-time recovery for annotations
- Infrastructure as Code (Terraform/CloudFormation)

**Recovery**:
- Lambda functions are stateless (automatic recovery)
- EC2 instance can be recreated from AMI
- RTO: <1 hour
- RPO: <1 hour (annotations only)

## Future Enhancements

### Phase 2 Features

1. **User Accounts and Persistence**
   - Save analysis results
   - Project management
   - Collaboration features

2. **Advanced Visualizations**
   - Call graphs
   - Data flow diagrams
   - Architecture diagrams

3. **IDE Integration**
   - VS Code extension
   - IntelliJ plugin
   - GitHub integration

4. **More Languages**
   - Rust, Go, Ruby, Swift
   - Assembly languages
   - Domain-specific languages

5. **AI Model Options**
   - Multiple LLM providers
   - Model selection by user
   - Fine-tuned models for specific languages

### Scalability Improvements

1. **Caching Layer**
   - Redis for session data
   - Cache common analysis results
   - Reduce Bedrock API calls

2. **Async Processing**
   - Queue-based architecture
   - Background job processing
   - Webhook notifications

3. **Distributed Processing**
   - Parallel analysis of large codebases
   - Distributed dependency graph generation
   - Map-reduce for code smell detection
