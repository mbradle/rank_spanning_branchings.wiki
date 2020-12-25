# Algorithm Description

The <tt>rank_spanning_branchings()</tt> function finds, in order by branching weight, the spanning branchings in a directed graph with weighted edges. If the order of a directed graph is <tt>N</tt>(, a spanning branching is an acyclic subgraph of that graph with <tt>N-1</tt> edges such that no vertex has indegree larger than one.  The weight of the branching is the sum of the weights of the edges in the branching. This function uses the [Camerini et al.](https://onlinelibrary.wiley.com/doi/abs/10.1002/net.3230100202) algorithm to compute the branchings in order by branching weight.  Once the routine finds a branching, the routine calls a user-supplied BranchingProcessor to process the branching and then moves on to find the next branching.  The user-supplied BranchingProcessor must take as input a [filtered view](https://www.boost.org/doc/libs/1_75_0/libs/graph/doc/filtered_graph.html) of the parent graph that gives the branching.

The [Camerini et al.](https://onlinelibrary.wiley.com/doi/abs/10.1002/net.3230100202) algorithm starts with a directed graph that has a single root vertex (that is, a vertex that has indegree equal to zero and outdegree not equal to zero).  The procedure <tt>RANK</tt> finds from the procedure <tt>BEST</tt> the spanning branching *A* with the largest branching weight, denoted *d(A)*. The [BranchingProcessor](https://github.com/mbradle/rank_spanning_branchings/blob/develop/README.md#branchingprocessor) is invoked on <i>A</i>, and if it returns true, the procedure continues.  The procedure <tt>NEXT</tt> is then invoked to find the edge *e* such that when *e* is removed from *G*, <tt>BEST</tt> will find the next largest branching. <tt>NEXT</tt> also returns *&delta;* such that *d(A)-&delta;* is the weight of the next largest branching.

<tt>RANK</tt> keeps a priority queue of tuples with elements *(weight, edge, branching, Y, Z)*.  The element *branching* is a set of edges giving a branching.  *Y* is a set of edges that must be included in a branching. *Z* is a set of edges that must be excluded from a branching.  After each evaluation of <tt>NEXT</tt>, the appropriate tuple is inserted into *Q*. The priority queue ranks tuples by the *weight* entry.  Once the maximum weight branching is found, <tt>RANK</tt> finds subsequent branchings by popping a tuple off the top of *Q* and running <tt>BEST</tt>.  Possible descendants are then evaluated with <tt>NEXT</tt>

<pre>
RANK(<i>G, BranchingProcessor()</i>)
  <i>A</i> := BEST(<i>G</i>, &Oslash;, &Oslash;)
  <b>if</b> (<i>!BranchingProcessor(A)</i>) return
  <i>(e,&delta;)</i> := NEXT(<i>G, A, &Oslash;, &Oslash;</i>)
  INSERT( <i>Q, (d(A) - &delta;, e, A, &Oslash;, &Oslash;)</i> )
  <b>while</b> (<i>Q != &Oslash;</i>)
    (<i>w, e, A, Y, Z</i>) := POP(<i>Q</i>)
    <i>Y'</i> := <i>Y U e</i>
    <i>Z'</i> := <i>Z U e</i>
    <i>A'</i> := BEST(<i>G, Y, Z'</i>)
    <b>if</b> (<i>!BranchingProcessor(A')</i>) return
    <i>(e',&delta;)</i> := NEXT(<i>G, A, Y', Z</i>)
    INSERT( <i>Q, (d(A) - &delta;, e', A, Y', Z)</i>)
    <i>(e',&delta;)</i> := NEXT(<i>G, A', Y, Z'</i>)
    INSERT( <i>Q, (w - &delta;, e', A', Y, Z')</i>)
  <b>end while</b>
  return
</pre>


The procedure <tt>BEST</tt> is the [Chu-Liu](https://ci.nii.ac.jp/naid/20000622233/)/[Edmond's](https://books.google.com.mx/books?hl=en&lr=&id=z0ThR0MFowkC&oi=fnd&pg=PA233&dq=optimum+branchings+edmonds&ots=9UljVdDy7h&sig=QB18Z6s-8vtoSt9m0A13TjYxV6s#v=onepage&q=optimum%20branchings%20edmonds&f=false) algorithm in the form adopted by [Tarjan](https://onlinelibrary.wiley.com/doi/abs/10.1002/net.3230070103) and
[Camerini et al.](https://onlinelibrary.wiley.com/doi/10.1002/net.3230090403) The procedure begins by constructing a subgraph <i>H</I> of <i>G</i>.  To construct <i>H</I>, the procedure loops over each edge in <i>Y</i> and removes from the graph every other edge with the same target.  This ensures that the edges in <i>Y</i> will be part of the branching found in this invocation of <tt>BEST</tt>.  The procedure then removes the edges in <i>Z</i> from the graph; thus, the edges in <i>Z</i> will not be part of the branching. <tt>BEST</tt> finds the largest edge into each vertex.  When a cycle forms, the cycle is condensed to a new vertex (such that the graph becomes <i>H<sub>C</sub></i>) and the weight of edges into the cycle (that is, into the new vertex) are modified.  The modification is such that, if <i>v</i> is a vertex in the cycle and is the invertex for edge <i>e</i> whose source is outside the cycle, the weight of <i>e</i> is modified by adding the weight of the least costly edge within the cycle and subtracting the weight of the cycle edge into <i>v</I>. This proceeds until all vertices have been examined.  The condensed graph is then expanded to give the best branching given the constraints <i>Y</i> and </i>Z</i>.

<pre>
BEST(<i>G, Y, Z</i>)
  <i>H := G<sub>YZ</sub></i>
  <i>B := &Oslash;</i>
  <i>&Gamma; := (V,&Oslash;)</i>
  <b>while</b> there exists an exposed vertex <i>v &ne; root</i> in <i>H</i> with respect to <i>B</i>
    let w<sub>H</sub></i> be the weighting function of <i>H</i>
    let <i>Q</i> be a priority queue of in edges of <i>v</i> ordered by <i>w<sub>H</sub></i>
    <i>b := TOP(Q)</i>
    <i>B := B U b</i>
    <i>&beta;(v) := b</i>
    <b>if</b> <i>B</i> contains a cycle <i>C</i> of <i>H</i> then
      <i>H := H<sub>C</sub></i>
      let <i>u</i> be the vertex of <i>H<sub>C</sub></i> corresponding to <i>C</i>
      add <i>u</i> to <i>&Gamma;</i>
      <b>for</b> each vertex <i>v'</i> in <i>C</i>
        make <i>v'</i> a child of <i>u</i> in <i>&Gamma;</i>
      </b>end for</b>
      <i>B := B - C</i>
    </b>end if</b>
  <b>end while</b>
  <b>while</b> <i>&Gamma;</i> contains non-isolated vertices
    find path in <i>&Gamma;</i> with vertices <i>v<sub>1</sub>, v<sub>2</sub>, ... v<sub>k</sub></i> such that <i>v<sub>1</sub></i> is any non-isolated root of <i>&Gamma;</i> and <i>v<sub>k</sub> = t(&beta;(v<sub>1</sub>))</i>
    <b>for</b> <i>h = 1, k - 1</i>
      &beta;(v<sub>h+1</sub>) := &beta;(v<sub>h</sub>)
      remove from <i>&Gamma;</i> vertex <i>v<sub>h</sub></i> and all edges directed out of <i>v<sub>h</sub></i>
    <b>end for</b>
  <b>end while</b>
  <i>A := {&beta;(v):v &ne; root is a vertex of G}</i>
  return <i>A</i>
</pre>

The procedure <tt>NEXT</tt> constructs the constrained graph <i>H</i> as in <tt>BEST</tt>.  It examines each edge in the branching to determine whether swapping an edge not in the input branching for an edge in the branching results in a smaller weight difference.  Only those alternative edges for which the target of the branching edge (to be replaced) is not an ancestor of the source of the alternative edge in the branching are allowed as possible swapped edges (as determined by procedure <tt>SEEK</tt>). Cycles are handled as in <tt>BEST</tt>.   <tt>NEXT</tt> returns the edge <i>e</i> that when removed from the input graph to <tt>BEST</tt> will give the next best branching and the weight difference between the current best branching and the next best descendent.

<pre>
NEXT(<i>G, A, Y, Z</i>)
  <i>H := G<sub>YZ</sub></i>
  <i>B := &Oslash;</i>
  <i>&delta; := &infin;</i>
  <b>while</b> there exists an exposed vertex <i>v &ne; root</i> in <i>H</i> with respect to <i>B</i>
    let w<sub>H</sub></i> be the weighting function of <i>H</i>
    let <i>Q</i> be a priority queue of in edges of <i>v</i> ordered by <i>w<sub>H</sub></i>
    <i>b := TOP(Q)</i> (ties among edges must be solved in favor of edges in <i>A</i>)
    <i>B := B U b</i>
    <b>if</b> <i>b &in; A - Y</i>
       <i>w' := SEEK(b, Q, A, H)</i>
       <b>if</b> <i>w<sub>H</sub>(b) - w' < &delta;</i>
         <i>e := b</i>
         <i>&delta; := w<sub>H</sub>(b) - w'</i>
       <b>end if</b>
    <b>end if</b>
    <b>if</b> <i>B</i> contains a cycle <i>C</i> of <i>H</i>
      H := H<sub>C</sub>
      B := B - C
    <b>end if</b>
  <b>end while</b>
  return <i>(e, &delta;)</i>
</pre>

<pre>
SEEK(<i>b, Q, A, H </i>)
  <b>for</b> <i>f in Q</i> (ordered iteration by <i>w<sub>H</sub></i>)
    <b>if</b> <i>f != b</i> and target of <i>b</i> is not an ancestor of source of <i>f</i> in <i>A</i>
      return <i>w<sub>H</sub>(f)</i>
    <b>end if</b>
  <b>end for</b>
  return -&infin;
</pre>

---

Copyright &copy; 2015-2020 Clemson University, [Bradley S. Meyer](mailto:mbradle@clemson.edu).