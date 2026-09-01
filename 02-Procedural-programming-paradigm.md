<html><head></head><body><h1>Procedural Programming</h1>
<p>Procedural programming is a programming paradigm where you write code as a sequence of step-by-step instructions, organized into <strong>procedures</strong> (also called functions or subroutines) that the computer executes in order.</p>
<h2>Core Idea</h2>
<p>Think of it like a recipe: do this, then this, then this. The program is a list of instructions, and procedures let you group related instructions together so you can reuse them instead of repeating code.</p>

### Characteristics of Procedural Programming:

- Code organized into functions/procedures (reusable blocks)
- Data and functions are separated (unlike OOP, where they are together in the class)
- Linear/sequential execution with branching (loops, conditionals)
- Emphasis on "what to do" (algorithms) instead of "who does it" (objects)

<h2>Key Characteristics</h2>
<p><strong>1. Procedures/Functions</strong>
Blocks of code that perform a specific task and can be called from anywhere in the program.</p>
<pre><code class="language-python">def calculate_area(length, width):
    return length * width

area1 = calculate_area(5, 3)
area2 = calculate_area(10, 2)
</code></pre>
<p><strong>2. Sequential execution</strong>
Code runs top to bottom, in the order it's written, unless redirected by control structures.</p>
<p><strong>3. Control structures</strong></p>
<ul>
<li><strong>Loops</strong> (<code>for</code>, <code>while</code>) — repeat actions</li>
<li><strong>Conditionals</strong> (<code>if</code>/<code>else</code>) — branch based on logic</li>
<li><strong>Function calls</strong> — jump to a procedure and return</li>
</ul>
<p><strong>4. Global and local state</strong>
Data is often stored in variables that procedures read from and modify — either local to a function or shared globally.</p>
<p><strong>5. Modularity through decomposition</strong>
Big problems are broken into smaller procedures, each handling one piece of the task.</p>
<h2>Example</h2>
<pre><code class="language-python">def get_input():
    return int(input("Enter a number: "))

def is_even(n):
    return n % 2 == 0

def main():
    num = get_input()
    if is_even(num):
        print(f"{num} is even")
    else:
        print(f"{num} is odd")

main()
</code></pre>
<p>This shows the typical flow: data comes in, procedures process it, and control moves predictably from one step to the next.</p>
<h2>Procedural vs. Other Paradigms</h2>

Paradigm | Core Unit | Focus
-- | -- | --
Procedural | Functions/procedures | Sequence of steps
Object-Oriented | Objects (data + behavior) | Modeling entities and their interactions
Functional | Pure functions | Avoiding shared state, composing functions


<p>Procedural programming is the foundation many other paradigms built on — languages like C, Pascal, and early BASIC are classic examples, and it's still how most people first learn to code because it maps closely to how we naturally think about tasks: "first do this, then do that."</p>
<h2>Strengths and Weaknesses</h2>
<p><strong>Strengths:</strong> simple to understand, easy to trace execution, efficient for straightforward tasks, low overhead.</p>
<p><strong>Weaknesses:</strong> can become hard to manage in large codebases (spaghetti code), global state can lead to bugs that are hard to track, less natural for modeling complex real-world entities with both data and behavior (where OOP often shines).</p>
<p>Want me to show how the same problem would look in an object-oriented or functional style for comparison?</p></body></html>