 # Naranjo Velilla - Online Art Gallery

## 📌 Project Overview
**Website:** [[Naranjovelilla.com](https://naranjovelilla.com/)](https://naranjovelilla.com)  
**Purpose:** Online Art Gallery  
**Technologies Used:** WordPress, Elementor, Elementor Pro, Custom Post Types (CPT UI), Advanced Custom Fields (ACF)  

This project was developed to enable the addition of artworks and artists into WordPress and to display:
- Each artwork with its assigned artist.
- Each artist with all the artworks linked to them.
- On an artwork page, other artworks from the same author.

## 📌 Custom Post Types (CPT)
### 1️⃣ **Artworks (`obras-de-arte`)**
- **Label:** Obras
- **Singular Label:** Obra
- **Description:** Available artworks
- **Has archive:** ✅ Yes
- **Public:** ✅ Yes
- **Show in REST API:** ✅ Yes
- **Menu Icon:** `dashicons-format-image`
- **Supports:** Title
- **Rewrite Enabled:** ✅ Yes

### 2️⃣ **Artists (`autores`)**
- **Label:** Autores
- **Singular Label:** Autor
- **Public:** ✅ Yes
- **Has archive:** ✅ Yes
- **Show in REST API:** ✅ Yes
- **Menu Icon:** `dashicons-admin-users`
- **Supports:** Title
- **Rewrite Enabled:** ✅ Yes

## 📌 Advanced Custom Fields (ACF)
### **Artist Fields (`autores`)**
- **nombre_del_autor** (Text)
- **ano_nacimiento** (Text)
- **ano_muerte** (Text)
- **bio_del_artista** (Textarea)
- **perfil_instagram** (URL)
- **website** (URL)
- **foto_del_artista** (Image)
- **obras_del_artista** (Post Object - Linked to Artworks)

### **Artwork Fields (`obras-de-arte`)**
- **nombre_de_la_obra** (Text)
- **nombre_del_autor** (Post Object - Linked to Artists)
- **fecha_nacimiento_autor** (Text)
- **dimensiones_de_la_obra** (Text)
- **descripcion_de_obra** (Textarea)
- **material_o_tecnica_de_elaboracion** (Text)
- **peso_aproximado** (Text)
- **ano_de_la_obra** (Text)
- **imagen_de_la_obra** (Image)

## 📌 Implemented Shortcodes
### **1️⃣ Display Artworks of an Author (`[obras_autor]`)
*(Previously provided code remains unchanged here)*

### **2️⃣ Display Author on an Artwork Page (`[acf_autor]`)
```php
function mostrar_autor_de_obra_shortcode() {
    if (!is_singular('obras-de-arte')) {
        return '<p>Error: Este shortcode solo funciona en una obra.</p>';
    }

    global $wpdb;
    $obra_id = get_the_ID();
    $autor_id = get_post_meta($obra_id, 'Nombre_del_autor', true);

    if (is_numeric($autor_id) && $autor_id > 0) {
        $autor_nombre = get_the_title($autor_id);
        $autor_url = get_permalink($autor_id);
    } else {
        $autor_nombre = get_post_meta($obra_id, 'nombre_del_autor', true);
        $autor_id = $wpdb->get_var($wpdb->prepare(
            "SELECT ID FROM wpni_posts WHERE post_type = 'autores' AND post_title = %s",
            $autor_nombre
        ));
        $autor_url = $autor_id ? get_permalink($autor_id) : '#';
    }

    if (!empty($autor_nombre)) {
        return '<p><strong>Autor:</strong> <a href="' . esc_url($autor_url) . '" style="color:#7B6A5A; text-decoration: none;">' . esc_html($autor_nombre) . '</a></p>';
    } else {
        return '<p>No se encontró un autor asignado.</p>';
    }
}
add_shortcode('acf_autor', 'mostrar_autor_de_obra_shortcode');
```

### **3️⃣ Display Artworks from the Same Author (`[obras_mismo_autor]`)
```php
function mostrar_obras_mismo_autor_shortcode() {
    if (!is_singular('obras-de-arte')) {
        return '<p>Error: Este shortcode solo funciona en una obra.</p>';
    }

    $obra_id = get_the_ID();
    $autor_id = get_post_meta($obra_id, 'Nombre_del_autor', true);

    if (!$autor_id) {
        return '<p>No se encontraron otras obras del mismo autor.</p>';
    }

    $obras_query = new WP_Query(array(
        'post_type'      => 'obras-de-arte',
        'posts_per_page' => -1,
        'post_status'    => 'publish',
        'meta_key'       => 'Nombre_del_autor',
        'meta_value'     => $autor_id,
        'post__not_in'   => array($obra_id),
    ));

    if ($obras_query->have_posts()) {
        ob_start();
        echo '<div class="obras-mismo-autor">';
        while ($obras_query->have_posts()) : $obras_query->the_post();
            $imagen_id = get_post_meta(get_the_ID(), 'imagen_de_la_obra', true);
            $imagen_url = wp_get_attachment_image_url($imagen_id, 'full');
            echo '<div class="obra-item">';
            if ($imagen_url) {
                echo '<a href="' . get_permalink() . '"><img src="' . esc_url($imagen_url) . '" alt="' . get_the_title() . '" style="width:300px; height:300px; object-fit:cover;"></a>';
            }
            echo '<h3><a href="' . get_permalink() . '" style="color:#7B6A5A; text-decoration: none;">' . get_the_title() . '</a></h3>';
            echo '</div>';
        endwhile;
        echo '</div>';
        wp_reset_postdata();
        return ob_get_clean();
    } else {
        return '<p>No se encontraron otras obras del mismo autor.</p>';
    }
}
add_shortcode('obras_mismo_autor', 'mostrar_obras_mismo_autor_shortcode');
```

---


## 📌 **Future Enhancements**
- Improved filtering options for artworks.
- AJAX-based search for artists.
- Elementor widgets for easier artwork display.

---
📌 **Author:** [[Juanpasalazar](https://github.com/juanpasalazar)](https://github.com/juanpasalazar)  
📌 **Company:** [[Agencia ParamoAds](https://paramoads.com/)](https://paramoads.com)