# PlaceXR

PlaceXR is an open-source research project that uses mixed reality (XR) to configure the *Loco Positioning System (LPS)*, while evolving into a broader toolbelt around virtual spaces and ultra-wideband (UWB) tracking with the LPS.

## Components

### [XR-PALS App](https://forms.gle/tWa9B7LgPGHihvW29)

The main XR application providing the mixed-reality interface for configuring the LPS.

<table border="0" style="border: none; border-collapse: collapse;">
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/placexr-de/xrpals.wizard">XR-PALS Wizard</a></h3>
      <p>A web-based wizard for setting up the LPS, synchronizing it with Crazyflie®, and inspecting live positioning data, with or without the XR-PALS app.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/placexr-de/xrpals.middleware">XR-PALS Middleware</a></h3>
      <p>This middleware provides the limited core functionality for transferring XR-PALS position data to the host PC.</p>
    </td>
  </tr>
</table>


| Feature | XR-PALS Wizard | Middleware |
|---|:---:|:---:|
| Guided setup workflow | ✓ | |
| Anchor placement reference | ✓ | |
| XR-PALS data reception | ✓ | ✓ |
| Manual YAML upload | ✓ | ✓ |
| Anchor review and editing | ✓ | |
| 3D environment preview | ✓ | |
| LPS synchronization | ✓ | |
| Live headset tracking | ✓ | |
| API | ✓ | ✓ |
| UI | Web-based GUI | Terminal |

### [ESP32-LPS](https://github.com/placexr-de/esp32-lps)

Two-way ranging with one Makerfab ESP32 UWB tag and up to 8 Bitcraze Loco Positioning nodes as anchors.

### [LPS Node Case](https://github.com/placexr-de/lps-node-case)

A 3D-printable case for LPS nodes that improves handling.

## Get Involved

Contributions are welcome:
- documentation,
- feature requests, and
- general feedback.

If you use XR-PALS in your research or projects, we would love to hear from you.

---

## Links

- Website: https://placexr.de  
