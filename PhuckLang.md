An embedded DSL (internal DSL) in Pharo, with a ChucK code generator as its backend.

Not a transpiler. A transpiler reads source text in one language and translates it to another, any program. We never read Pharo source: arbitrary Pharo code stays Pharo. Only messages sent to Ck* objects produce ChucK.
More than an API. An API calls into something that runs now. Here the calls build a program that runs later in another language, with its own types, time model and rules (s wait:, s random:to:). That is what makes it a language.
Embedded because its syntax is plain Pharo (messages, blocks, cascades), so you get the browser, debugger, tests and completion for free.
<html><head></head><body><h1>PhuckLang: first implementation design (draft, 2026-09-30)</h1>
<p>PhuckLang builds ChucK source from Pharo objects. It is a <strong>recorder</strong>, not a transpiler: Smalltalk code runs once, at generation time, and every message sent to a <code>Ck*</code> object writes ChucK text instead of doing the work itself.</p>
<p>Packages:</p>
<ul>
<li><code>PhuckLang</code>: all <code>Ck*</code> classes (UGens, expressions, recorder, program, writer).</li>
<li><code>Phuck-Core</code>: VM side (<code>PhuckVM</code>, <code>PhuckShred</code>, <code>PhuckCode</code>). <code>PhuckLang</code> depends on it, never the reverse.</li>
<li><code>Phuck-Tests</code>: tests and example instruments (<code>CkSynth</code>).</li>
</ul>
<hr>
<h2>1. Why a <code>CkObject</code> root</h2>
<p>Everything that becomes a <strong>named thing in ChucK</strong> (a UGen variable, a Chugraph instance) must answer the same three questions when code is generated:</p>

Question | Method | Example
-- | -- | --
What is my ChucK variable name? | ckName | synth1, osc, dac
What is my ChucK type? | ckClassName | SinOsc, CkSynth
How are my auto names numbered? | ckPrefix, counterKey | synth + counter of CkSynth


<p>All UGen messages go through two methods on <code>CkUGen</code>: <code>set:to:</code> (parameters) and <code>call:with:</code> (ChucK method calls). New UGens only add one-line methods calling these.</p>
<p>Values are printed with <code>ckCode</code>, so a Pharo number, a <code>Duration</code>, a <code>CkRandom</code> or a <code>CkArg</code> can all be used wherever ChucK expects a value.</p>
<h2>4. Recording a shred</h2>
<pre><code class="language-smalltalk">CkShred new loop: [ :s |
	synth freq: (s random: 200 to: 800); keyOn.
	s wait: 250 milliSeconds ]
</code></pre>
<ol>
<li><code>CkShred &gt;&gt; record</code> creates a <code>CkRecorder</code> and evaluates the block once, with the recorder as <code>s</code> and as <code>CkCurrentRecorder value</code>.</li>
<li>Every UGen message appends a statement and marks the UGen as <em>touched</em>.</li>
<li><code>s random:to:</code> answers a <code>CkRandom</code> expression, evaluated by ChucK on each iteration.</li>
<li><code>s wait:</code> appends <code>&lt;dur&gt; =&gt; now;</code>.</li>
<li><code>loop:</code> wraps the statements in <code>while (true) { }</code>, <code>do:</code> prints them once.</li>
</ol>
<p><strong>Trap to keep tested:</strong> <code>(200 to: 800) atRandom</code> runs in Pharo once and bakes a constant. Randomness, conditions and loops that must happen in ChucK go through <code>s</code>.</p>
<h2>5. Printing a program</h2>
<p><code>CkProgram &gt;&gt; ckSource</code>:</p>
<ol>
<li>Record each shred.</li>
<li><code>CkGraphWriter</code> starts from the touched UGens, walks <code>inputs</code>/<code>outputs</code> to find the whole connected graph, then for each root (no inputs, not builtin) prints the chain, declaring each UGen the first time it appears: <code>CkSynth synth1 =&gt; dac;</code>.</li>
<li>Build-time params: <code>0.5 =&gt; osc.gain;</code>.</li>
<li>Shred bodies.</li>
</ol>
<p>Output for the example above:</p>
<pre><code class="language-chuck">CkSynth synth1 =&gt; dac;
while (true) {
  synth1.freq(Math.random2f(200, 800));
  synth1.keyOn();
  250::ms =&gt; now;
}
</code></pre>
<h2>6. Instruments as ChucK classes (<code>CkChugraph</code>)</h2>
<pre><code class="language-smalltalk">CkChugraph &lt;&lt; #CkSynth
	slots: { #osc . #env . #filter };
	package: 'Phuck-Tests'.

CkSynth &gt;&gt; build
	osc := CkSqrOsc new named: 'osc'.
	env := CkADSR new named: 'env'.
	filter := CkLPF new named: 'filter'.
	osc =&gt; env =&gt; filter =&gt; self outlet

CkSynth &gt;&gt; freq: aNumber
	&lt;ckMethod&gt;
	osc freq: aNumber

CkSynth &gt;&gt; keyOn
	&lt;ckMethod&gt;
	env keyOn
</code></pre>
<ul>
<li>
<p><strong>Definition</strong> (<code>CkSynth ckDefinition</code>): a private instance (<code>basicNew</code>) runs <code>build</code>; the graph is printed from <code>outlet</code>; each <code>&lt;ckMethod&gt;</code> is recorded by calling it with <code>CkArg</code>s (<code>a</code>, <code>b</code>, ...), which gives the function body.</p>
<pre><code class="language-chuck">public class CkSynth extends Chugraph {
  SqrOsc osc =&gt; ADSR env =&gt; LPF filter =&gt; outlet;
  fun void freq(float a) { a =&gt; osc.freq; }
  fun void keyOn() { env.keyOn(); }
}
</code></pre>
</li>
<li>
<p><strong>Use</strong> (<code>CkSynth new</code>): answers a <code>CkChugraphRef</code>. Its <code>doesNotUnderstand:</code> turns any <code>&lt;ckMethod&gt;</code> selector into a ChucK call (<code>synth1.freq(...)</code>) instead of running the Pharo body. It names itself from the instrument class (<code>synth1</code>) and prints its type as <code>CkSynth</code>.</p>
</li>
<li>
<p><strong>Loading into the VM</strong>: <code>CkProgram &gt;&gt; asPhuck</code> collects the Chugraph classes it uses and calls <code>PhuckVM &gt;&gt; ensureDefined:</code> for each; the VM keeps a set of defined classes so each is compiled once per VM.</p>
</li>
</ul>
<h2>7. Compile, then spork</h2>
<pre><code class="language-smalltalk">code := shred asPhuck.   "PhuckCode: source generated, instruments defined, nothing playing"
s1 := code spork.        "PhuckShred"
s2 := code spork.        "second independent instance"
s1 remove.
</code></pre>
<ul>
<li><code>PhuckCode</code> holds <code>vm</code>, <code>source</code>, <code>program</code>.</li>
<li><code>spork</code> calls <code>PhuckVM &gt;&gt; run:</code> which answers a <code>PhuckShred</code> or signals <code>PhuckCompileError</code>.</li>
<li>For now compile errors only show at spork time (the shim compiles and sporks in one call). Planned: <code>phuck_check_code</code> in the shim to fail early in <code>asPhuck</code>.</li>
<li><code>global</code> variables are shared by all sporks of the same code; plain vars are per spork.</li>
</ul>
<h2>8. Tests (Phuck-Tests)</h2>
<ul>
<li><code>testSynthDefinition</code>: <code>CkSynth ckDefinition</code> equals the class source above.</li>
<li><code>testShredSource</code>: the example shred prints the program above (no VM needed).</li>
<li><code>testSpork</code>: <code>asPhuck spork</code> answers a shred with <code>id &gt; 0</code>, removed in <code>ensure:</code>.</li>
</ul>
<p><code>setUp</code> calls <code>CkObject resetCounters</code>.</p>
<h2>9. Known limits (next red tests)</h2>
<ul>
<li>Linear chains only (<code>outputs first</code>): no branching, no feedback.</li>
<li><code>&lt;ckMethod&gt;</code> arguments are always <code>float</code>, return type always <code>void</code>.</li>
<li>One shred per program (several should become <code>spork ~</code> functions sharing the graph).</li>
<li>Redefining a public class in the same VM fails: needs automatic versioning (<code>CkSynth_v2</code>) or a VM reset.</li>
<li>No expression arithmetic yet (<code>CkBinOp</code>, <code>adaptToNumber:andSend:</code>).</li>
<li>No <code>var:init:</code>, <code>global:init:</code>, <code>for:from:below:do:</code>, <code>if:then:else:</code>, <code>cycle:</code>.</li>
</ul>
<h2>10. Roadmap</h2>
<ol>
<li>Graph + build-time params (done in draft)</li>
<li>Live parameters: <code>global:init:</code> + <code>setValue:parameter:</code></li>
<li>Expressions: <code>CkBinOp</code>, <code>CkGetter</code>, <code>CkCall</code>, <code>CkDur</code></li>
<li>Time sugar: <code>every:do:</code>, <code>for:</code>, <code>after:do:</code>, <code>on:do:</code>, <code>times:</code></li>
<li>State and control: <code>var:init:</code>, <code>for:from:below:do:</code>, <code>if:then:else:</code>, <code>cycle:</code></li>
<li>Integration: <code>replace:</code> on the bar, offline render test</li>
<li>Chugraph instruments (done in draft), then versioning</li>
<li>Later: <code>spork</code> inside shreds, dynamic UGens/polyphony, MIDI, array getter in the shim</li>
</ol></body></html>