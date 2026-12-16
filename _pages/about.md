---
permalink: /
title: "Hello!"
excerpt: "About me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

My name is **Gentian Zavalani**. I completed my PhD in March 2026 under the supervision of [Oliver Sander](https://tu-dresden.de/mn/math/numerik/sander/startseite) and [Michael Hecht](https://sites.google.com/view/prof-dr-michael-hecht/home?authuser=0) at [TU Dresden](https://tu-dresden.de/mn/math/numerik), Germany.

My research lies at the intersection of numerical analysis, partial differential equations, and scientific computing. I am particularly interested in numerical integration and the numerical solution of partial differential equations on surfaces.

More recently, my work on numerical integration has led me to the beautiful subject of rational approximation.

## Research

<div class="home-research">
  <!-- Filters for the research figures in dark mode. -->
  <svg xmlns="http://www.w3.org/2000/svg" width="0" height="0" aria-hidden="true" focusable="false" style="position:absolute">
    <defs>
      <filter id="night-surface" color-interpolation-filters="sRGB">
        <!-- Separate the coloured data from neutral paper and lettering. -->
        <feColorMatrix type="saturate" values="0" result="gray"/>
        <feBlend in="SourceGraphic" in2="gray" mode="difference"/>
        <feColorMatrix values="0 0 0 0 0  0 0 0 0 0  0 0 0 0 0  16 16 16 0 0"/>
        <!-- Keep the neutral midpoint of a continuous colour scale. -->
        <feMorphology operator="dilate" radius="2"/>
        <feMorphology operator="erode" radius="2" result="colour"/>
        <feColorMatrix in="SourceGraphic" values="1 0 0 0 0  0 1 0 0 0  0 0 1 0 0  -2.66 -2.66 -2.66 0 7.98"/>
        <feComposite in2="colour" operator="in" result="surface"/>
        <feColorMatrix in="gray" values="-.79 0 0 0 .87235  0 -.79 0 0 .89980  0 0 -.79 0 .93118  0 0 0 1 0" result="labels"/>
        <feComposite in="surface" in2="labels" operator="over"/>
      </filter>
      <filter id="night-plot" color-interpolation-filters="sRGB">
        <!-- Reverse lightness for axes and labels while retaining the curve hues. -->
        <feColorMatrix values=".30235 -.56 -.61 0 .95  -.60 .22980 -.48 0 .96  -.64 -.64 .43118 0 .99  0 0 0 1 0"/>
      </filter>
    </defs>
  </svg>

  <article>
    <div class="integration-figures">
      <img draggable="false" src="/files/Swiss_cheese.png" alt="Gaussian curvature on the Swiss cheese surface, discretized with 2,944 triangles" width="1072" height="782">
      <img draggable="false" src="/files/clenshaw_convergence_for_Swiss_cheese_linf_update.png" alt="Relative error in total Gaussian curvature versus polynomial degree for Clenshaw–Curtis quadrature and four recursive node sets on triangles" width="1400" height="1011">
    </div>
    <div>
      <h3>Surface integration</h3>

      <p>In collaboration with <a href="https://tu-dresden.de/mn/math/numerik/sander/startseite">Oliver Sander</a> and <a href="https://sites.google.com/view/prof-dr-michael-hecht/home?authuser=0">Michael Hecht</a>, I have developed a <a href="https://epubs.siam.org/doi/full/10.1137/24M1707274" title="High-Order Integration on Regular Triangulated Manifolds Reaches Super-Algebraic Approximation Rates through Cubical Re-parameterizations">high-order method for integrating functions over triangulated manifolds</a>. We reparametrize the triangulation as a cubical mesh and interpolate both the integrand and the volume element on Chebyshev–Lobatto grids. Michael Hecht and I have also developed a <a href="https://link.springer.com/chapter/10.1007/978-3-031-86169-7_51" title="High-Order Numerical Integration on Regular Embedded Surfaces">quadrature scheme for closed surfaces</a> that combines spectral differentiation with Clenshaw–Curtis quadrature.</p>

      <p>With <a href="https://elimashehu.github.io/">Elima Shehu</a> and <a href="https://sites.google.com/view/prof-dr-michael-hecht/home?authuser=0">Michael Hecht</a>, I have shown how cancellation on symmetric triangulations gives <a href="https://link.springer.com/article/10.1007/s40314-024-02611-y" title="A Note on the Rate of Convergence of Integration Schemes for Closed Surfaces">an extra order of accuracy in surface integration</a> for even polynomial degrees. With <a href="https://tu-dresden.de/mn/math/numerik/das-institut/beschaeftigte/hanne.hardering?set_language=en">Hanne Hardering</a> and <a href="https://simon-praetorius.me/">Simon Praetorius</a>, I have extended this analysis to <a href="https://arxiv.org/pdf/2607.29466" title="Odd behaviour of even geometries: an explanation for superconvergent geometric consistency errors">weighted integrals involving surface normals and curvature</a>.</p>
    </div>
  </article>

  <article>
    <img draggable="false" src="/files/rd_other.png" alt="Activator concentration at times 0, 20 and 200 on a surface of genus five (top) and a tube around a trefoil knot (bottom)" width="1920" height="1465">
    <div>
      <h3>Fast solvers for surface PDEs</h3>

      <p>I have developed a <a href="https://arxiv.org/abs/2604.03097">fast direct solver for elliptic PDEs on triangulated surfaces</a> based on the hierarchical Poincaré–Steklov (HPS) method. The solver uses spectral collocation with Proriol–Koornwinder–Dubiner polynomials on each triangle.</p>

      <p>In collaboration with <a href="https://sites.google.com/view/prof-dr-michael-hecht/home?authuser=0">Michael Hecht</a>, I have developed a second formulation, square-squeezed HPS (SS-HPS), which preserves the tensor-product Chebyshev grid of quadrilateral HPS. I have applied these methods to a range of stationary and time-dependent problems on surfaces, including the Laplace–Beltrami and biharmonic equations, variable-coefficient elliptic equations, and reaction–diffusion systems. I have also studied pattern formation in coupled Turing systems.</p>
    </div>
  </article>

  <article>
    <img draggable="false" src="/files/starfish-cubature.png" alt="Red cubature nodes tracing five arms inside the blue boundary of a starfish-shaped domain" width="1116" height="862">
    <div>
      <h3>Cubature from rational approximation</h3>

      <p>I have developed a <a href="https://doi.org/10.1093/imanum/drag161">method for constructing cubature rules</a> for analytic functions on planar domains based on the Cauchy–Green formula and the AAA algorithm. For area integrals, the method approximates <i style="text-decoration: overline" aria-label="z bar">z</i> on the boundary by a rational function whose interior poles and residues determine the cubature nodes and weights.</p>

      <p>I have applied this method to the numerical recovery of classical quadrature identities and the evaluation of nearly singular logarithmic and Cauchy volume potentials. An interesting feature of the method is that the computed nodes often trace out the analytic skeleton of the domain.</p>
    </div>
  </article>
</div>

## Teaching

In the winter semester of 2025/26, I taught a course on **Approximation Theory** at [TU Dresden](https://tu-dresden.de/mn/math/numerik). The course covered the theoretical foundations and practical aspects of function approximation and interpolation with high-order polynomials, trigonometric series, and rational functions.

[Notes on Approximation Theory](/files/Notes%20on%20Approximation%20Theory.pdf){:target="_blank" rel="noopener"} (PDF)
