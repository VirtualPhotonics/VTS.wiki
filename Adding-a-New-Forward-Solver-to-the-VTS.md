<p>Bring up the VTS project In Visual Studio<br /> <br /> Browse to the location of the existing forward solvers:<br /> Core/Vts/Modeling/ForwardSolvers/<br /> <br /> In File System:<br /> &hellip;\vts\src\Vts\Modeling\ForwardSolvers\<br /> <br /> Here you will see the the list of all the existing forward solvers<br /> <img title="ForwardSolvers" src="/VirtualPhotonics/VTS/wiki/images/Adding a New Forward Solver_ForwardSolvers.png" alt="ForwardSolvers" /><br /> <br /> To create a new forward solver, in Visual Studio right click on the ForwardSolvers folder and select Add &rarr; Class&hellip;<br /> <img title="AddClass" src="/VirtualPhotonics/VTS/wiki/images/Adding a New Forward Solver_AddClass.png" alt="AddClass" /><br /> <br /> Name the class and click the Add button.<br /> <img title="AddNewItemDialog" src="/VirtualPhotonics/VTS/wiki/images/Adding a New Forward Solver_AddNewItemDialog.png" alt="AddNewItemDialog" /><br /> <br /> Visual Studio will create a class within the Vts.Modeling.ForwardSolvers namespace with the name you gave the file.<br /> </p>
<div style="color: black; background-color: white;">
<pre><span style="color: blue;">namespace</span> Vts.Modeling.ForwardSolvers
{
    <span style="color: blue;">public</span> <span style="color: blue;">class</span> ReallyAwfulForwardSolver
    {
    }
}
</pre>
</div>
<p>Inherit from the ForwardSolverBase class. <br /> Type a : after the name of the class and a list of options should appear, select ForwardSolverBase.<br /> To automatically implement the class, after typing or selecting ForwardSolverBase click CTRL + . or highlight the smart tag to the bottom left of the name and select "Implement abstract class 'ForwardSolverBase'.<br /> </p>
<div style="color: black; background-color: white;">
<pre>    <span style="color: blue;">public</span> <span style="color: blue;">class</span> ReallyAwfulForwardSolver : ForwardSolverBase
    {
        <span style="color: blue;">public</span> <span style="color: blue;">override</span> <span style="color: blue;">double</span> RofRho(OpticalProperties op, <span style="color: blue;">double</span> rho)
        {
            <span style="color: blue;">throw</span> <span style="color: blue;">new</span> NotImplementedException();
        }
...
</pre>
</div>
<p>Remove the line of code that throws a not implemented exception and replace it with your Forward Solver code<br /> </p>
<div style="color: black; background-color: white;">
<pre>        <span style="color: blue;">public</span> <span style="color: blue;">override</span> <span style="color: blue;">double</span> RofRho(OpticalProperties op, <span style="color: blue;">double</span> rho)
        {
            <span style="color: blue;">return</span> 0.01 * (op.Musp * op.Mua * rho);
        }
</pre>
</div>
<p>To allow you to select your new Forward Solver from the GUI interface, you need to add a line of code under ForwardSolverType in the enums file which can be found here:<br /> Core/Vts/Common/Enums.cs<br /> <br /> In File System:<br /> &hellip;\vts\src\Vts\Common\Enums.cs<br /> </p>
<div style="color: black; background-color: white;">
<pre>    <span style="color: blue;">public</span> <span style="color: blue;">enum</span> ForwardSolverType
    {
        PointSourceSDA,
        DistributedPointSourceSDA,
        DistributedGaussianSourceSDA,
        DeltaPOne,
        MonteCarlo,
        Nurbs,
        pMC,
        DiscreteOrdinates
        ReallyAwful
    }
</pre>
</div>
<p><br /> If you compile and run the GUI, you will see your new forward solver added to the list.<br /> <img title="ReallyAwfulForwardSolver" src="/VirtualPhotonics/VTS/wiki/images/Adding a New Forward Solver_ReallyAwfulForwardSolver.png" alt="ReallyAwfulForwardSolver" /></p>