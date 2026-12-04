---
# Leave the homepage title empty to use the site title
title: ""
date: 2022-10-24
type: landing

design:
  # Default section spacing
  spacing: "3rem"

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      text: ""
      # Show a call-to-action button under your biography? (optional)
      # button:
      #   text: Download CV
      #   url: uploads/resume.pdf
    design:
      css_class: system
      background:
        color: '#185a5c'
        text_color_light: true
  # - block: markdown
  #   content:
  #     title: '📚 My Research'
  #     subtitle: ''
  #     text: |-
  #       Use this area to speak to your mission. I'm a research scientist in the Moonshot team at DeepMind. I blog about machine learning, deep learning, and moonshots.

  #       I apply a range of qualitative and quantitative methods to comprehensively investigate the role of science and technology in the economy.
        
  #       Please reach out to collaborate 😃
  #   design:
  #     columns: '1'
  # - block: collection
  #   id: papers
  #   content:
  #     title: Featured Publications
  #     filters:
  #       folders:
  #         - publication
  #       featured_only: true
  #   design:
  #     view: article-grid
  #     columns: 2
  - block: collection
    id: papers
    content:
      title: Recent Publications
      text: ""
      filters:
        folders:
          - publication
        exclude_featured: false
      count: 0
    design:
      view: citation
  # - block: collection
  #   id: talks-old
  #   content:
  #     title: Recent Talks
  #     filters:
  #       folders:
  #         - talks
  #     count: 0
  #   design:
  #     view: citation
  - block: markdown
    id: talks
    content:
      title: 'Recent Talks'
      subtitle: ''
      text: |-
        #### Bird of Prey
        &emsp;<sub>Eurocrypt (2026), Rome, Italy</sub><br>
        ####
        #### Secure Cloud Storage
        &emsp;<sub>Eurocrypt (2026), Rome, Italy</sub><br>
        ####
        #### A Closer Look at Falcon
        &emsp;<sub>Eurocrypt (2026), Rome, Italy</sub><br>
        &emsp;<sub>Lattice Seminar Royal Holloway (2026), Egham, UK</sub><br>
        &emsp;<sub>Aarhus Crypto Group (2025), Aarhus, Denmark</sub><br>
        &emsp;<sub>TU Darmstadt (2025), Darmstadt, Germany</sub><br>
        &emsp;<sub>University of Mannheim (2025), Mannheim, Germany</sub><br>
        &emsp;<sub>UC San Diego (2024), San Diego, CA, USA</sub><br>
        &emsp;<sub>Microsoft Research (2024), Redmond, WA, USA</sub>
        ####
        #### The Pre-Shared Key Modes of HPKE
        &emsp;<sub>Asiacrypt (2023), Guangzhou, China</sub>
        ####
        #### Private Set Intersection based on Fully Homomorphic Encryption
        &emsp;<sub>Cybersecurity Conference (2022), Mannheim, Germany</sub>
        ####
        #### Secure Branching Program Evaluation
        &emsp;<sub>GI Crypto Day (2021), Virtual</sub>
        ####
    design:
      columns: '2'
  - block: markdown
    id: service
    content:
      title: 'Service'
      subtitle: ''
      text: |-
        <div style="display: flex; gap: 4rem; flex-wrap: wrap; width: min(1100px, 90vw); max-width: none; position: relative; left: 50%; transform: translateX(-50%);">
        <div style="flex: 1 1 250px;">

        #### Program Committees
        - 2027 Crypto

        </div>
        <div style="flex: 1 1 250px;">

        #### Reviewing
        - 2027: DCC, PQ Crypto
        - 2026: DCC, Eurocrypt, S&P
        - 2025: ACNS, Eurocrypt, PKC
        - 2024: Eurocrypt
        - 2023: Crypto, TCC

        </div>
        </div>
    design:
      columns: '1'
  - block: markdown
    id: miscellaneous
    content:
      title: 'Miscellaneous'
      subtitle: ''
      text: |-
        My My Erdős–Bacon number is 5 with the following paths:

        #### Erdős
        - Me → Eike Kiltz → Mario Szegedy → Paul Erdős
        - Me → Krzysztof Pietrzak → Mario Szegedy → Paul Erdős

        #### Bacon
        - Me → Jennifer Lawrence → Kevin Bacon
        - Me → Jesse Plemons → Kevin Bacon
        - Me → Woody Harrelson → Kevin Bacon
        - Me → Lili Taylor → Kevin Bacon
    design:
      columns: '1'
  - block: markdown
    id: contact
    content:
      title: Contact
      subtitle: ''
      text: |-
        Signal: Jonas.5026 <br>📧 jjanneck@uwaterloo.ca <br>🏢 Building MC, Room 6002, 200 University Ave W, Waterloo
    design:
      background:
        color: '#185a5c'
        text_color_light: true
      # Choose how many columns the section has. Valid values: '1' or '2'.
      columns: '1'
---
