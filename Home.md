Welcome to the DFT-cvg wiki!

<img width="628" height="620" alt="image" src="https://github.com/user-attachments/assets/ae098b19-1451-4ee9-bac8-5e2fbed1909d" />


 cd workdir/HEAS/Pd/

submit.sh --jobname pp2 --cmd "gen_PP.sh --pp_filename Pd.UPF"

./loop.sh --pp Pd.UPF




[ff](figs/Screenshot_2024-12-12_17-00-12.png)

<pre>
The Gauss’ Law:
Gauss’ law states that the total electric flux through any closed surface is equal to 1/ε₀ times the total charge enclosed by that surface.
Mathematically (integral form):
Electric flux = ∮ E · dS = Q_enclosed / ε₀
Differential Form
The differential (point) form of Gauss’ law is:
divergence of E = ρ / ε₀
Written as:
∇ · E = ρ / ε₀
where
E = electric field
ρ = volume charge density
ε₀ = permittivity of free space
➡️ Physical Significance of Gauss’ Law
• Electric charges are sources or sinks of electric field.
• The law connects electric field with charge distribution.
• Only charges inside the Gaussian surface contribute to the net flux.
• Charges outside the surface produce equal inward and outward flux, giving zero net contribution.
➡️ Electric Flux
-Electric flux through a surface is defined as:
Electric flux = E · A cosθ
-For a closed surface:
Total flux = ∮ E · dS
where
θ = angle between E and surface normal
➡️Applications of Gauss’ Law
Gauss’ law is mainly used to calculate electric fields for highly symmetric charge distributions.
Application 1:
 Electric Field Due to an Infinitely Long Straight Charged Wire
Let:
Linear charge density = λ
Distance from wire = r
Choose a cylindrical Gaussian surface of radius r and length L.
Electric field magnitude is constant on the curved surface and perpendicular to it.
Total flux = E × (2πrL)
Charge enclosed = λL
Using Gauss’ law:
E(2πrL) = λL / ε₀
Therefore,
E = λ / (2π ε₀ r)
Direction: radially outward for positive charge
Application 2:
 Electric Field Due to an Infinite Plane Sheet of Charge
Let:
Surface charge density = σ
Choose a cylindrical “pillbox” Gaussian surface.
Electric field passes normally through both flat faces.
Total flux = EA + EA = 2EA
Charge enclosed = σA
Using Gauss’ law:
2EA = σA / ε₀
Therefore,
E = σ / (2ε₀)
Important result:
The electric field is independent of distance from the sheet.
Application 3: 
Electric Field Due to a Uniformly Charged Spherical Shell.
Let:
Total charge = Q
Radius of shell = R
Case 1: Outside the shell (r > R)
Gaussian surface is a sphere of radius r.
Total flux = E(4πr²)
Charge enclosed = Q
Using Gauss’ law:
E(4πr²) = Q / ε₀
So,
E = Q / (4π ε₀ r²)
This is the same as the field of a point charge.
Case 2:
 Inside the shell (r < R)
Charge enclosed = 0
Using Gauss’ law:
E(4πr²) = 0
So,
E = 0
Conclusion:
Electric field inside a charged spherical shell is zero.
Application 4:
 Electric Field Due to a Uniformly Charged Solid Sphere.
Let:
Total charge = Q
Radius of sphere = R
Charge density:
ρ = Q / (4/3 πR³)
Case 1:
 Outside the sphere (r > R)
Charge enclosed = Q
Electric field:
E = Q / (4π ε₀ r²)
Case 2: 
Inside the sphere (r < R)
Charge enclosed within radius r:
Q_enclosed = ρ × (4/3 πr³)
Substitute ρ:
Q_enclosed = Qr³ / R³
Using Gauss’ law:
E(4πr²) = Qr³ / (ε₀R³)
So,
E = Qr / (4π ε₀ R³)
Result:
Electric field increases linearly with r inside the solid sphere.
Application 5:
 Electric Field Inside a Conductor
Electric field inside a conductor is zero.
All excess charge resides on the outer surface.
If σ is surface charge density, then just outside the conductor:
E = σ / ε₀
Advantages of Gauss’ Law
• Simplifies electric field calculations
• Works efficiently for symmetrical systems
• One of the fundamental Maxwell’s equations
Limitations of Gauss’ Law
-Cannot directly calculate E for irregular charge distributions
-Requires high symmetry for easy application

</pre>
<img width="800" height="499" alt="image" src="https://github.com/user-attachments/assets/ca64e986-185d-4a44-b5d2-c17d2858c73c" />

<img width="750" height="550" alt="image" src="https://github.com/user-attachments/assets/7a84df1f-0943-4e5a-b191-7c0b624ebaab" />

<img width="736" height="552" alt="image" src="https://github.com/user-attachments/assets/ff5921a2-d765-4f7b-af51-fd7e2fcbedc4" />

<pre>
LASER 
A laser (Light Amplification by Stimulated Emission of Radiation) is a device that produces a highly focused, intense beam of coherent light through a process of optical amplification, unlike normal light which spreads out and contains multiple wavelengths. This unique light is created when electrons in atoms absorb energy, get "excited," and then release photons (light particles) as they return to their normal state, creating identical waves that amplify into a powerful, single-color beam. Lasers are crucial in many fields, from barcode scanners and medical surgery to cutting metal and scientific research, due to their precision, intensity, and unique properties.
Features of Laser Light:
Laser light is quite unique compared to ordinary light sources like bulbs or sunlight. Its characteristics stem from the principles of Light Amplification by Stimulated Emission of Radiation (LASER). Here are the main characteristics of laser light:
1. Monochromatic –
Laser light has a single wavelength (or color), unlike ordinary light, which is a mixture of many wavelengths.
This makes it highly pure in color and frequency.
2. Coherent –
All the light waves in a laser beam are in phase with each other, both in space and time.
Coherence is why laser light can be focused into very narrow beams and used for interference-based applications.
3. Highly Directional –
Laser beams are very narrow and do not spread out much, unlike ordinary light that diverges.
This allows laser light to travel long distances without significant dispersion.
4. High Intensity –
Because the light is concentrated in a narrow beam, it can have very high energy per unit area, making it powerful enough to cut or burn materials.
5. Polarized (in many lasers) –
The electric field of laser light oscillates in a single plane, unlike ordinary light, which is usually unpolarized.
6. Stimulated Emission Origin –
Laser light is produced through stimulated emission, meaning that incoming photons stimulate excited atoms to emit more photons with the same phase, direction, and wavelength.
7. Low Divergence –
Laser light spreads very little over distance, allowing it to stay concentrated over kilometers.
APPLICATIONS OF LASER
Laser light is used in a wide range of applications due to its unique properties—coherence, monochromaticity, high intensity, and directionality. Here’s a detailed breakdown by category:
1. Medical Applications
• Surgery: 
Laser scalpels are used for precise cutting with minimal bleeding (e.g., eye surgery, tumor removal).
• Eye treatment:
 Corrects vision (LASIK) and treats retinal problems.
• Dental procedures: 
Removal of decay or tissue reshaping.
• Skin therapy: 
Removing tattoos, scars, or unwanted hair.
2. Communication
-Fiber optic communication: 
Laser light carries information over long distances with minimal loss.
-Satellite communication:
 For transmitting signals over long distances with high precision.
3. Industrial Applications
-Cutting and welding: 
Metals, plastics, and other materials can be cut or joined with high precision.
-Engraving and printing: 
Used in marking, barcodes, and 3D printing.
-Material processing: 
Hardening surfaces, drilling tiny holes, or etching patterns.
4. Scientific and Research
•Spectroscopy: 
Analyzing chemical composition using laser light.
•Holography: 
Recording 3D images using coherent light.
•Measuring distances:
 LIDAR and interferometry for precise distance or speed measurement.
•Nuclear fusion research:
 High-energy lasers help initiate fusion reactions.
5. Military and Defense
-Targeting and range finding:
 Laser rangefinders measure distances accurately.
-Missile guidance: 
Lasers guide precision weapons.
-Directed energy weapons:
 Experimental applications to disable targets.
6. Consumer Electronics
•CD/DVD/Blu-ray players:
 Lasers read and write data.
•Laser printers: 
Use laser beams to print text and images with high resolution.
7. Entertainment and Displays
-Laser light shows: 
Creating visual effects in concerts and events.
-Projectors: 
High-quality, bright images using laser light sources.
</pre>
<img width="720" height="464" alt="image" src="https://github.com/user-attachments/assets/30851517-67c1-4021-966d-693b19b2297f" />


<img width="850" height="345" alt="image" src="https://github.com/user-attachments/assets/b64cc921-74a1-4145-b390-45dfdf1abef2" />



<img width="736" height="1318" alt="image" src="https://github.com/user-attachments/assets/dd25a283-39a8-4dc8-a005-731e75d37b1b" />

