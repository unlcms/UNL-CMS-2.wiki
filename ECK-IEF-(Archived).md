Outdated. We've replaced ECK/IEF with Paragraphs. Below is for reference just in case.

https://www.drewbolles.com/2016/01/14/better-hero-banners-with-entities-drupal-8/

A simple template looks like: eck-entity--band--quote.html.twig

    <div class="wdn-band wdn-band-neutral-seperator wdn-light-neutral-band"{{ attributes }}>
      <div class="wdn-inner-wrapper">
        <blockquote class="wdn-quote">
          {{  entity.field_quote }}
          <cite class="wdn-quoter">
            {{  entity.field_quoter }} <span class="quoter-context">{{  entity.field_quoter_context }}</span>
          </cite>
        </blockquote>
      </div>
    </div>
