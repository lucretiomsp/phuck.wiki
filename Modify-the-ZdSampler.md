<html><head></head><body><h1>Adding ZdSampler instruments to <code>zdSamplerCode</code></h1>
<p><code>zdSamplerCode</code> returns one ChucK program as a Pharo string:</p>
<ol>
<li>the <code>ZdSampler</code> class</li>
<li>the samples root (<code>"TURBO_ROOT" =&gt; string turbo;</code>), replaced by Pharo with the absolute path of <code>TurboSamples</code> next to the image</li>
<li>one block per instrument</li>
<li>one polling loop that updates every instrument each sample</li>
</ol>
<p>Each instrument plays the samples in one subfolder of <code>TurboSamples</code>, e.g. <code>TurboSamples/rim</code>.</p>
<h2>Add an instrument</h2>
<p>Pick a name (a valid ChucK identifier, e.g. <code>snare</code>) and its subfolder, then add three things.</p>
<p><strong>1. Globals</strong> (after the <code>turbo</code> line):</p>
<pre><code class="language-chuck">global int snareNote; global int snareGate; global int snareIndex;
</code></pre>
<p><strong>2. Instance and default note</strong>:</p>
<pre><code class="language-chuck">ZdSampler snare(turbo + "/snare") =&gt; dac;
60 =&gt; snareNote;
</code></pre>
<p>The <code>60 =&gt; snareNote;</code> line matters: globals start at 0, and note 0 plays five octaves down.</p>
<p><strong>3. A line in the polling loop</strong>:</p>
<pre><code class="language-chuck">while (samp =&gt; now)
{
    rim.update(rimNote, rimGate, rimIndex);
    kick.update(kickNote, kickGate, kickIndex);
    snare.update(snareNote, snareGate, snareIndex);
}
</code></pre>
<p>That's all. Missing or empty folders print an error at compile time and the instrument stays silent.</p>
<h2>Rules</h2>
<ul>
<li><strong>No single quotes</strong> anywhere in the ChucK code: it lives inside a Pharo string literal.</li>
<li><strong>No backslashes</strong> in paths: always forward slashes.</li>
<li><strong>Names must be unique.</strong> Two instruments can share a subfolder (<code>ZdSampler rim2(turbo + "/rim")</code>), but not a name.</li>
<li><strong>Subfolder names</strong> must match the folder on disk exactly (case matters on Linux).</li>
</ul>
<h2>Playing from Pharo</h2>
<p>For an instrument named <code>snare</code>:</p>

Global | Meaning
-- | --
snareNote | pitch; 60 plays the sample at original speed
snareIndex | which file in the folder (alphabetical, wraps around)
snareGate | 0 to 1 triggers, 1 to 0 releases


<p>Set note and index before raising the gate, so the trigger uses the new values.</p>
<h2>Optional per instrument settings</h2>
<p>Put these after the instance line:</p>
<pre><code class="language-chuck">snare.setADSR(1::ms, 200::ms, 0.0, 50::ms);   // one-shot, no sustain
snare.setLevel(0.6);
snare.setRootNote(48);
snare.setRetrigOnNote(0);                       // note change does not retrigger
</code></pre>
<h2>Test</h2>
<p><code>ZdSamplerCodeTest</code> checks the globals, the instance line and the update line for each name in <code>testDeclaresGlobalsForEachInstance</code>. Add the new name to the <code>#( ... )</code> arrays there.</p></body></html>